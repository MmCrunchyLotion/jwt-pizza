# Curiosity Report: Proxmox

A while back, my cousin mentioned that he had his own email server running at home, which led to me asking how he had set this up, in addition to why. He introduced me to Proxmox and explained how it allowed him to run his own home labs and several VMs from one machine. As I learned more about what DevOps entails, I looked back on this conversation and realized that it would potentially be a useful replacement for some portions of the DevOps pipeline, primarily for testing code in a staging environment.

## Overview

Looking at the Proxmox website, there are 4 main products under the Proxmox umbrella: the Proxmox Virtual Environment (PVE), the Proxmox Backup Server (PBS), the Proxmox Mail Gateway, and the Proxmox Datacenter Manager (PDM). All but the mail gateway are relevant for DevOps work, as they replace or supplement various portions of the AWS suite. Each of their products are open-source, and are released under the [GNU Affero General Public License](https://www.gnu.org/licenses/agpl-3.0.en.html). The Virtual Environment is based on Debian GNU/Linux and works by combining KVM (Kernel-based Virtual Machine) with LXC containers, and is designed to allow you to manage clusters of Linux containers or entire VMs from a single system. It is advertised to be used to virtualize IT infrastructure, and even claims to be able to dynamically handle compute capacity. The Backup Server is a client-server solution that allows you to back up data locally in the form of virtual machines, or containers. The Datacenter Manager allows you to manage multiple PVEs from a single location, while giving information about what machines are being used and how. The Datacenter Manager is designed to link to machines running Proxmox PVE regardless of their cluster or region.
While looking on forums, and speaking to my cousin, it seems like there are people that use Proxmox in place of AWS or in addition to it. It seems to be a personal preference thing, and there seems to be trade offs for using various configurations of Proxmox and AWS. There are lots of resources that need to be used in addition to Proxmox to create a more robust local version of AWS, and Proxmox seems to need more configuration and custom work than AWS.

## DevOps implications

AWS costs money, so do other hosting services. This cost isn't upfront and is instead dynamic, it depends on what services you use and how often they are used. With Proxmox PVE it is possible to replace some of the third-party infrastructure with local machines that have an initial cost plus the energy that they need to run. It may take more time to set up and maintain equipment locally, but once the software is up and running it can handle automated tasks just like a third-party service would. Proxmox can replace EC2 services using PVEs, it can support S3 clouds using PBS, and it can support RDS by hosting databases in PVEs. Ultimately, the needs of the application will determine which is more cost and time effective.

| AWS Service | Proxmox Equivalent                             | Connecting Proxmox to AWS                                                   | Self-Hosting AWS Service on Proxmox                                       |
| ----------- | ---------------------------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| **S3**      | None in PVE; **PBS 4+** supports S3 datastores | Point Proxmox Backup Server to an AWS S3 bucket for offsite backups         | Enable **Ceph RADOSGW** on Proxmox, or run **MinIO / Garage** in a VM/LXC |
| **EC2**     | **Proxmox VE** (KVM VMs + LXC containers)      | Convert Proxmox disks via `qemu-img` and import to EC2 for DR               | Use **Cloud-Init** templates + **Terraform** to mimic EC2 workflows       |
| **RDS**     | None                                           | Connect Proxmox VMs to an external AWS RDS instance over VPN/Direct Connect | Run databases in VMs, or deploy **CloudNativePG / Percona Everest**       |

## Testing

I tried to set up a database locally that be able to push changes to AWS, though there are other things that I could have tried this seemed like the most straight forward and would let me figure out the ways that the systems speak to one another.

**Goal:** keep a PostgreSQL database on Proxmox and a matching copy on Amazon RDS. RDS itself cannot run on Proxmox, so the local copy is standard PostgreSQL in an LXC container.

**Functionality:**

- Sync is one-way (local to RDS) and covers a single schema, `app`.
- The connection uses TLS over a public endpoint, limited to one IP address, in place of a VPN or Direct Connect. <-- this is something that I could improved later

**Prerequisites:** a working Proxmox VE host with internet access, and an AWS account.

| Steps                      |
| -------------------------- |
| 1. Create the RDS instance |
| 2. Create the container    |
| 3. Connect the two         |
| 4. Run the test            |

### 1. Create the RDS instance

In the AWS console, I went to RDS and created a database by following instructions in masteryLS.

### 2. Create the container

In the Proxmox host shell, I looked up the newest Debian 13 template and created a container.

```bash
pveam update
TEMPLATE=$(pveam available --section system \
  | awk '/debian-13-standard.*amd64/ {print $2}' | sort -V | tail -n 1)
echo "$TEMPLATE"
pveam download local $TEMPLATE
pct create 200 local:vztmpl/$TEMPLATE --hostname pgtest --unprivileged 1 \
  --features nesting=1 --memory 1024 --cores 1 --rootfs local-lvm:8 \
  --net0 name=eth0,bridge=vmbr0,ip=dhcp
pct start 200
pct enter 200
```

Inside the container, I installed PostgreSQL and noted the public IP:

```bash
apt update && apt install -y postgresql curl nano
curl -4 https://checkip.amazonaws.com
su - postgres
```

As the `postgres` user, I created the local database and sample data:

```bash
createdb -T template0 -E UTF8 --locale=C.UTF-8 labdb
psql labdb <<'SQL'
CREATE SCHEMA app;
CREATE TABLE app.notes (
  id         serial PRIMARY KEY,
  body       text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);
INSERT INTO app.notes (body) VALUES ('first'), ('second'), ('third');
SQL
```

### 3. Connect the two

In the RDS security group, I set the inbound rule to allow PostgreSQL (port 5432) only from the public IP found above, followed by `/32`.

Back in the container (still as `postgres`), I downloaded the RDS certificate bundle, saved the password, and set the endpoint. It was copied from the instance's "Connectivity & security" tab; `REPLACE_ME` was the unique ID that AWS put in the address:

```bash
curl -fsSO https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem
read -rsp 'RDS password: ' PW; echo
echo "*:5432:labdb:postgres:$PW" > ~/.pgpass && chmod 600 ~/.pgpass; unset PW
export RDS_HOST=pgtest.REPLACE_ME.us-east-1.rds.amazonaws.com
```

I created a script `nano sync.sh`, and run `chmod +x sync.sh` so it was executable.

```bash
#!/usr/bin/env bash
# One-way sync of the "app" schema: local PostgreSQL -> Amazon RDS.
# Local is the source of truth. The remote "app" schema is replaced on every sync.
#
# Usage:  RDS_HOST=<endpoint> ./sync.sh          sync, then verify
#         RDS_HOST=<endpoint> ./sync.sh check    verify only
set -euo pipefail

LOCAL="${LOCAL:-dbname=labdb}"
REMOTE="${REMOTE:-host=${RDS_HOST:?set RDS_HOST} port=5432 dbname=labdb user=postgres sslmode=verify-full sslrootcert=$HOME/global-bundle.pem}"

# Print one line per table: name | row count | checksum of all rows
fingerprint() {
  psql "$1" -XAtq -v ON_ERROR_STOP=1 <<'SQL'
SET timezone = 'UTC';
SET datestyle = 'ISO, YMD';
SELECT format(
  'SELECT %L, count(*), md5(coalesce(string_agg(t::text, chr(10) ORDER BY t::text), '''')) FROM %I.%I AS t',
  tablename, schemaname, tablename)
FROM pg_tables WHERE schemaname = 'app' ORDER BY tablename
\gexec
SQL
}

verify() {
  local here there
  here="$(fingerprint "$LOCAL")"
  there="$(fingerprint "$REMOTE")"
  if [[ "$here" == "$there" ]]; then
    printf 'MATCH\n%s\n' "$here"
  else
    printf 'MISMATCH\n--- local\n%s\n--- remote\n%s\n' "$here" "$there"
    return 1
  fi
}

if [[ "${1:-}" != "check" ]]; then
  dump="$(mktemp)"
  trap 'rm -f "$dump"' EXIT
  # Dump to a file first, so a failed dump never reaches the remote.
  pg_dump "$LOCAL" --schema=app --no-owner --no-privileges --file="$dump"
  # One transaction: if any statement fails, the remote keeps its old copy.
  psql "$REMOTE" -Xq -v ON_ERROR_STOP=1 --single-transaction \
    -c 'SET client_min_messages = warning' \
    -c 'DROP SCHEMA IF EXISTS app CASCADE' \
    -f "$dump" >/dev/null
  echo "Synced at $(date -Is)"
fi

verify
```

### 4. Test setup

```bash
# A. First sync (expect MATCH, 3 rows)
./sync.sh

# B. Change only the local copy (expect MISMATCH)
psql labdb -c "INSERT INTO app.notes (body) VALUES ('fourth');
               UPDATE app.notes SET body = 'changed' WHERE id = 1;
               DELETE FROM app.notes WHERE id = 2;"
./sync.sh check

# C. Sync again (expect MATCH)
./sync.sh
```

### Limitations

- Each sync replaces the whole remote `app` schema, so any changes made directly in RDS are lost. This suits small test databases only.
- The copies are identical only as of the last sync. Writes made during a sync or check can show as a mismatch.
- The check compares table names, row counts, and row contents. It does not compare indexes, permissions, or sequence values.
- Continuous replication and a VPN connection would be the next things to test for a production-like setup.

### Conclusion

I want to spend more time over Christmas break playing around with Proxmox since it is easier to set up VE's and VM's without needing to install a VM to my school laptop, which is filled with random junk from all my different classes. I think that there are a lot of DevOps applications for Proxmox, however it really depends on the company or application that it is being applied to. If there is a large company that can afford to use AWS or another third-parties servers and machines, then that may be easier since they do the maintenance and upkeep. However I do think that setting up a PBS to handle backups might be beneficial in every situation, since it is essentially a free backup in case of emergencies. I also think that it makes more sense to host the infrastructure for a staging environment in local virtual server in addition to one that is remote. I would feel more comfortable having the local computer have all the backups in addition to AWS since there are more redundancies in the case that something goes catastrophically wrong.
