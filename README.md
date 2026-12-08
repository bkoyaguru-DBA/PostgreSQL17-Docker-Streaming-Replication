# PostgreSQL17-Docker-Streaming-Replication
# PostgreSQL 17 Streaming Replication on Docker (Single EC2 Instance)

Setup: Amazon Linux 2023 EC2 host, two PostgreSQL 17 containers (primary + replica), asynchronous streaming replication.

| Item | Value |
|------|-------|
| Host | `pg-docker` (EC2, AL2023) |
| Primary container | `pg17-primary`, host port 5432, data in `/u01/primary_data` |
| Replica container | `pg17-replica`, host port 5433, data in `/u02/replica_data` |
| Docker network | `pg-network` |
| Replication user | `repuser` |

Important: This is useful for learning and testing replication. It is not high availability because both containers share the same EC2 instance. If EC2 fails, both databases become unavailable.

---

## 1. Install Docker

```bash
sudo dnf update -y
sudo dnf install -y docker
sudo systemctl start docker
sudo systemctl enable docker
sudo systemctl status docker
```

Verify the install:

```bash
docker run hello-world
docker ps -a
```

Expected: the `hello-world` container shows `Exited (0)`.

---

## 2. Create Data Directories

```bash
mkdir -p /u01/primary_data
mkdir -p /u02/replica_data
sudo chown -R 999:999 /u01/primary_data
sudo chown -R 999:999 /u02/replica_data
```

- UID `999` is the `postgres` user inside the official image.
- Both folders need this owner. The replica runs as `postgres` and must be able to write to its folder.

---

## 3. Create a Docker Network

Containers on the same custom bridge network can reach each other by container name.

```bash
docker network create pg-network
```

---

## 4. Start the Primary

```bash
docker run -d \
  --name pg17-primary \
  --network pg-network \
  -p 5432:5432 \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=pass@123 \
  -v /u01/primary_data:/var/lib/postgresql/data \
  postgres:17 \
  -c wal_level=replica \
  -c max_wal_senders=10 \
  -c max_replication_slots=10 \
  -c wal_keep_size=256MB
```

Check it:

```bash
docker ps
docker exec -it pg17-primary pg_isready
```

Expected: `/var/run/postgresql:5432 - accepting connections`

---

## 5. Create the Replication User (on Primary)

```bash
docker exec -it pg17-primary psql -U postgres -d postgres
```

```sql
\du
CREATE USER repuser WITH REPLICATION LOGIN PASSWORD 'welcome123';
```

---

## 6. Allow the Replica to Connect (pg_hba.conf)

```bash
docker exec -u postgres pg17-primary bash -c \
"echo 'host replication repuser 0.0.0.0/0 scram-sha-256' >> /var/lib/postgresql/data/pg_hba.conf"

docker exec -it pg17-primary psql -U postgres -d postgres -c "SELECT pg_reload_conf();"
docker exec -it pg17-primary psql -U postgres -d postgres -c "SHOW wal_level;"
```

Expected: `wal_level = replica`

---

## 7. Start the Replica

The container waits for the primary, runs `pg_basebackup`, then starts Postgres in standby mode.

```bash
docker run -d \
  --name pg17-replica \
  --network pg-network \
  -p 5433:5432 \
  -e PGPASSWORD='welcome123' \
  -v /u02/replica_data:/var/lib/postgresql/data \
  --user postgres \
  --entrypoint bash \
  postgres:17 \
  -c "until pg_isready -h pg17-primary -p 5432 -U postgres; do sleep 2; done; \
      pg_basebackup \
      -h pg17-primary \
      -p 5432 \
      -U repuser \
      -D /var/lib/postgresql/data \
      -Fp -Xs -P -R; \
      exec postgres"
```

Flags used by `pg_basebackup`:

- `-Fp` plain format
- `-Xs` stream WAL while the backup runs
- `-P` show progress
- `-R` write `standby.signal` and connection settings automatically

```bash
docker ps
```

Both containers should show `Up`.

---

## 8. Verify Replication

### On the primary

```bash
docker exec -it pg17-primary psql -U postgres -d postgres
```

```sql
\x
SELECT * FROM pg_stat_replication;
```

Look for:

- `usename = repuser`
- `application_name = walreceiver`
- `state = streaming`
- `sync_state = async`
- `sent_lsn`, `write_lsn`, `flush_lsn`, `replay_lsn` all equal (no lag)

### Test with data (on the primary)

```sql
CREATE DATABASE poc;
\c poc
CREATE TABLE employees (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    department VARCHAR(100)
);
INSERT INTO employees (name, department)
VALUES ('John', 'IT'), ('David', 'HR'), ('Smith', 'Finance');
```

### On the replica

```bash
docker exec -it pg17-replica psql -U postgres -d postgres
```

```sql
\l
\c poc
\dt
SELECT count(*) FROM employees;     -- expect 3
SELECT pg_is_in_recovery();         -- expect t
SELECT * FROM pg_stat_wal_receiver; -- expect status = streaming
```

If the table and 3 rows appear on the replica, replication works.

---

## 9. Known Weak Spots (Fix Before Calling This "Done")

- **Replica will break on restart.**
  - The container always runs `pg_basebackup` first. On restart, the data folder is not empty, so the backup fails and the container exits.
  - Fix: only run `pg_basebackup` if `/var/lib/postgresql/data/PG_VERSION` does not exist, then start `postgres`.
- **No replication slot (`slot_name` is empty).**
  - If the replica is down longer than `wal_keep_size` (256MB) allows, it falls behind and cannot recover.
  - Fix: create a physical slot and add `-S <slot_name>` to `pg_basebackup`. Watch disk usage, because slots keep WAL until the replica reads it.
- **`pg_hba.conf` allows `0.0.0.0/0`.**
  - Anyone who can reach port 5432 can attempt a replication login.
  - Fix: use the Docker network range (for example `172.18.0.0/16`).
- **Passwords are plain text** in commands and shell history. Use env files or Docker secrets, and change `pass@123` and `welcome123`.
- **Same host means no real high availability.** If the EC2 instance or its disk dies, both copies are lost. This is a learning/POC setup only.
- **Ports 5432/5433 are published on the host.** Keep them closed in the EC2 security group unless you need outside access.
- **`pg_hba.conf` change is inside the data folder.** It survives restarts, but it is lost if you recreate the primary with an empty folder.
