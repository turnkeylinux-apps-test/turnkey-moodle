# Upgrade path: Moodle 4.0.5 (PHP 7.4) -> Moodle 5.3 (Debian PHP 8.4)

This appliance is upgraded in place, one step at a time. The exact order, the
checks to pass between one step and the next and the rollback are in
[UPGRADE-ROADMAP.txt](overlay/root/UPGRADE-ROADMAP.txt), installed as
`/root/UPGRADE-ROADMAP.txt`.

| Step | Script (`/usr/local/bin`)  | Result                                      |
|------|----------------------------|---------------------------------------------|
| 1    | `tkl-upgrade-1-moodle41`   | Moodle 4.1, PHP 7.4                         |
| 2    | `tkl-upgrade-2-php81`      | Moodle 4.1, PHP 8.1                         |
| 3    | `tkl-upgrade-3-moodle45`   | Moodle 4.5, PHP 8.1                         |
| 4    | `tkl-upgrade-4-php83`      | Moodle 4.5, PHP 8.3                         |
| 5    | `tkl-upgrade-5-moodle53`   | Moodle 5.3, PHP 8.3                         |
| 6    | `tkl-upgrade-6-php-debian` | Moodle 5.3, PHP 8.4 (Debian, no sury.org)   |

After each step: `tkl-upgrade-check`. Minor updates: `tkl-upgrade-minor`.

To move the site to separate appliances instead, one for each Moodle release,
see the `UPGRADE.md` of the `moodle405-beta` branch.
