# Upgrade path: from `moodle405-beta` to `moodle41-beta`

Moodle cannot be upgraded from 4.0.5 to 5.3 in one step. Each step has its own
appliance, with a PHP version supported by its Moodle release:

| Appliance        | Moodle       | PHP              | Can be upgraded from |
|------------------|--------------|------------------|----------------------|
| `moodle405-beta` | 4.0.5        | 7.4 (sury.org)   | 3.6 or later         |
| `moodle41-beta`  | 4.1.x (LTS)  | 8.1 (sury.org)   | 3.9 or later         |
| `moodle45-beta`  | 4.5.x (LTS)  | 8.2 (sury.org)   | 4.1.2 or later       |
| `moodle53-beta`  | 5.3.x (LTS)  | 8.4 (Debian)     | 4.4 or later         |

This guide moves a site from this appliance (Moodle 4.0.5, PHP 7.4) to the next
one (Moodle 4.1, PHP 8.1): database and data directory are copied to a newly
installed `moodle41-beta`, where Moodle upgrades them. The old appliance is not
modified, apart from the maintenance mode, so it is also the way back.

Moodle 4.0 and 4.1 are no longer supported by Moodle: use them only as steps
of the upgrade, not for a site open to the Internet.

## Before starting

- Take a snapshot or a backup of both machines.
- List the additional plugins and themes. For each one, get the version for
  Moodle 4.1: it will be needed in step 3.
- Keep the same host name for the site: move the DNS record at the end. If the
  name has to change, see "Notes".

Run all the commands as root.

## 1. On the old appliance (`moodle405-beta`)

Close the site, then export database and data directory:

```bash
runuser -u www-data -- php /var/www/moodle/admin/cli/maintenance.php --enable
mkdir -p -m 700 /root/moodle-migration
mariadb-dump --skip-ssl --single-transaction --default-character-set=utf8mb4 moodle > /root/moodle-migration/moodle.sql
tar -C /var/moodledata --exclude=./cache --exclude=./localcache --exclude=./temp --exclude=./sessions -czf /root/moodle-migration/moodledata.tar.gz .
```

Copy them to the new appliance (replace `NEW_HOST`):

```
scp -r /root/moodle-migration root@NEW_HOST:/root/
```

## 2. On the new appliance (`moodle41-beta`): import

This **replaces the content of the new site**. Its `config.php`, with its own
database password, must be kept: do not copy the old one.

```bash
runuser -u www-data -- php /var/www/moodle/admin/cli/maintenance.php --enable
mariadb --skip-ssl -e "DROP DATABASE moodle; CREATE DATABASE moodle DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
mariadb --skip-ssl --default-character-set=utf8mb4 moodle < /root/moodle-migration/moodle.sql
find /var/moodledata -mindepth 1 -delete
tar -C /var/moodledata -xzf /root/moodle-migration/moodledata.tar.gz
tkl-set-moodle-perms --harden -mp /var/www/moodle -md /var/moodledata
```

The site stays in maintenance mode: the flag comes with the data directory.

## 3. On the new appliance: additional plugins

Install the version for Moodle 4.1 of each additional plugin, in the same
directory as on the old site (from Moodle 5.1 on, under
`/var/www/moodle/public/`). Skip this step if there are none.

## 4. On the new appliance: upgrade

```bash
runuser -u www-data -- php /var/www/moodle/admin/cli/upgrade.php --non-interactive
tkl-set-moodle-perms --harden -mp /var/www/moodle -md /var/moodledata
runuser -u www-data -- php /var/www/moodle/admin/cli/maintenance.php --disable
```

Log in with the accounts of the old site (the `admin` password is the old one
too) and check courses, files and plugins before going on.

When everything works, delete `/root/moodle-migration` on both machines: it
contains personal data.

Then follow the `UPGRADE.md` of `moodle41-beta`, up to `moodle53-beta`.

## Notes

- If the host name changes, the links saved in the contents must be updated
  with `admin/tool/replace/cli/replace.php`: take a backup first.
- Paths are the appliance defaults; the actual ones are recorded in
  `/etc/turnkey-moodle-release`.
- Updates within the installed series are done with Git (`git fetch --tags`,
  then `git checkout` of the new tag), as per "Git for Administrators":
  https://docs.moodle.org/en/Git_for_Administrators
