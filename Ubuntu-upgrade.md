### Command
#### Check
```
do-release-upgrade -c
```
#### Upgrade to devel
Works only from latest LTS.
```
do-release-upgrade -d
```
#### Silent
```
do-release-upgrade -f DistUpgradeViewNonInteractive
```
### Bugs
`do-release-upgrade` doesn't warn about broken network connection. Instead it says that it didn't found any new releases.
### Files
#### Config
/etc/update-manager/release-upgrades
#### Log
/var/log/dist-upgrade
#### Other
/etc/lsb-release

`do-release-upgrade` highly depends on this file. Make sure it exists, otherwise fix by reinstalling `base-files`.