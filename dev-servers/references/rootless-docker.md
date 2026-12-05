# Rootless Docker dev stacks: diagnosis and recovery

For dev containers (Sail/Compose) running under a user's **rootless** dockerd.

## Which daemon
- Every rootless user has its own dockerd. `docker inspect <name>` run as a different user (even a sudoer) answers `no such object`. Look up container names and PIDs **as the user who owns the stack**.
- Host PIDs of container processes run as subuids (e.g. `166534`). The owning user can't signal them from the host.

## A container reports unhealthy
1. Read the health log before assuming the service is down: `docker inspect <c> --format '{{json .State.Health}}'`. Then test the service directly (for MySQL: `mysql -h127.0.0.1 ...` inside the container, or `php artisan db:show` from the app container). A healthcheck can fail while the service works.
2. Check whether the compose config actually in effect matches the files: compare `docker inspect -f '{{.Created}}' <c>` with the override file's mtime (`stat -c %y`), and `{{json .Config.Entrypoint}}` with what the override declares. An override saved after the container was created was never applied, so recreate it.
3. Check confinement: `docker exec <c> cat /proc/1/attr/current`. Under rootless Docker, containers get no AppArmor profile of their own. A **host** profile for the same binary path (e.g. host-native MySQL's `/usr/sbin/mysqld (enforce)`) attaches to the container's process. The process then can't read `/etc/my.cnf` (so its socket and other defaults are wrong, and healthchecks miss the socket) and can't receive signals. Healthy looks like `rootlesskit (unconfined)`.

## Fix for a host AppArmor profile hijacking a container binary
In the per-machine `docker-compose.override.yml` (gitignored), run a copy of the binary from a different path so the host profile doesn't match by path:
```yaml
mysql:
    entrypoint: [sh, -c, 'cp -f /usr/sbin/mysqld /usr/local/sbin/mysqld && exec docker-entrypoint.sh "$$@"', --]
    # the copy derives basedir /usr/local, so point it back at the error-message files
    command: ["mysqld", "--lc-messages-dir=/usr/share/mysql-8.0"]
```
Validate with `docker compose config -q`, then `docker compose up -d --no-deps --force-recreate mysql`. Verify that health is `healthy`, `/proc/1/attr/current` shows unconfined, and the logs have no `[ERROR]` lines.

## Removing a confined container that won't stop
`docker stop`/`rm -f` fail with `could not kill container: permission denied` because AppArmor blocks the signal. Only host root can kill it:
1. As the owning user, get the PID and confirm the process: `docker inspect -f '{{.State.Pid}}' <c>`, then `ps -o pid,user,cmd -p <pid>`. Check `{{.HostConfig.RestartPolicy.Name}}`; with `no`, the confined copy won't come back on its own.
2. Give the user a **literal** command with the PID filled in, and `-t` so sudo can prompt: `ssh -t <you>@<host> 'sudo kill -9 <pid>'`. Never hand over a command that does a `docker` lookup as the sudo user (wrong daemon) or runs sudo over ssh without `-t` (no tty for the password).
3. Then, as the owner: `docker rm -f <c>`, plus remove any `<hash>_<name>` leftover from a failed recreate, and `docker compose up -d --no-deps <svc>`.

## Before recreating a container whose data is in tmpfs
Recreating wipes it. Count the tables first (`information_schema.tables`). If the database has data, dump it with `mysqldump -h127.0.0.1 ... --databases <db>` without hiding stderr, and check that the dump contains `CREATE TABLE` before trusting it. A pipeline with `2>/dev/null` silently produces a 130-byte empty gzip.
