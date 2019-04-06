`resume=` argument must use UUID! `/dev/sdaX` doesn't work.

Dell has a special hibernate handling which changes (temporarily, not visible by `efibootmgr`) efi boot order. After that it tries to boot some other EFI entry (presumable Windows, with some additional options). If there is no other EFI entries (in Bios), it won't boot with error "No bootable devices found".

`efibootmgr` boot order differs from what is set in bios. Should figure this out.

### Fix
#### pm-utils 
`HIBERNATE_MODE=shutdown` set in `/etc/pm/config.d/00local` will fix this (option for `/sys/power/disk`).

#### systemd
```
cat > /etc/systemd/sleep.conf 
[Sleep]
HibernateMode=shutdown
```

### Hibernate method
```
cat /sys/power/disk
[platform] shutdown reboot suspend test_resume
```

This displays that default is `platform` mode which leads to Dell boot failure above.

### pm-utils vs systemd
Systemd replaced `pm-utils`, so last one should be uninstalled.

https://unix.stackexchange.com/questions/484550/pm-suspend-vs-systemctl-suspend

### Add hibernate menuentry to KDE shutdown
http://ubuntuhandbook.org/index.php/2018/05/add-hibernate-option-ubuntu-18-04/

### More info
```
man systemd-sleep.conf
```
