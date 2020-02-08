### Command
#### Check
```
do-release-upgrade -c
```
#### Requirements
1. upgraded packages (`apt-get update && apt-get upgrade`);
2. enough /var space (last time it asked ~2 gb of free space).
#### Upgrade to devel
Works only from latest LTS.
```
do-release-upgrade -d
```
#### Silent (+ cleanup)
```
export DEBIAN_FRONTEND=noninteractive
do-release-upgrade -f DistUpgradeViewNonInteractive
rm /etc/apt/sources.list.d/*.save
```
### Bugs
`do-release-upgrade` doesn't warn about broken network connection. Instead it says that it didn't found any new releases.
### Files
#### Config
/etc/update-manager/release-upgrades
#### Log
/var/log/dist-upgrade
#### Update `/etc/lsb-release`
`do-release-upgrade` highly depends on `/etc/lsb-release`. Make sure it exists, otherwise fix by reinstalling `base-files`:

```
apt-get install base-files software-properties-common python3-apt python-apt-common
```

* `base-files` contains `/etc/lsb-release` itself;
* `python-apt-common` contains templates to read `lsb-release`;
* `software-properties-common` contains `add-apt-repository` binary;
* `python3-apt` contains library to use templates by `add-apt-repository`.

Alas, no one depends on each other's version properly...
