> [!IMPORTANT]
> This guide shows how to migrate Redis-Split 3 metadata to the RDS format. You cannot migrate metadata from earlier versions of Redis-Split.

----

#### 1. Stop sync daemon and all instances

```bash
service rds-sync stop
rds stop-all
```

#### 2. Rename directory with Redis-Split data

_You can find path to this directory in `/etc/redis-split.knf` → `main:dir`._

```bash
mv /opt/redis-split /opt/redis-split-old
```

#### 3. Remove Redis-Split packages from the system

```bash
yum remove redis-split redis-split-sync
```

#### 4. Install the latest version of RDS packages

```bash
yum update kaos-repo
yum install rds rds-sync
```

#### 4.1. `[OPTIONAL]` Switch to Redis version-pinned packages

```
yum remove redis redis-cli
yum install redis70
```

#### 5. Copy Redis instances data to RDS

```bash
cp -rp /opt/redis-split-old/data/* /opt/rds/data/
cp -rp /opt/redis-split-old/log/* /opt/rds/log/
rm -f /opt/rds/log/redis-split.log /opt/rds/log/redis-split-sync.log
chown redis:redis -R /opt/redis-split-old/log/* /opt/redis-split-old/data/*
```

#### 6. Convert Redis-Split metadata using `rds-migrator`

```bash
cp -rp /opt/redis-split-old/meta /opt/rds/meta/
rds-migrator -C /opt/rds
```

#### 7. Configure RDS instance

```bash
rds go
```

#### 8. Regenerate configuration files for all instances

```bash
rds regen all
```

#### 9. Verify that the migration went well

Start any instance and check logs:

```bash
rds start 1
rds log 1
```

Launch other instances:

```bash
rds start-all
```

#### 10. Remove metadata backup

```bash
rm -f /opt/rds/meta/*.tar.gz
```

#### 11. Remove old Redis-Split data

```bash
rm -rf /opt/redis-split-old
```
