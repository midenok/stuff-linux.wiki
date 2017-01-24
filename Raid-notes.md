### Mount Synology volume
```
mdadm --assemble --force /dev/md0 /dev/sdb3
mount /dev/vg1/volume_1 /mnt
```