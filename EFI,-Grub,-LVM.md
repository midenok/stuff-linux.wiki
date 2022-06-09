### Short tips
After changing root partition you have to:
1. Install GRUB somewhere
```
grub-install /dev/new_partition
```
Try `-v` to troubleshoot.
`grub-mkdevicemap` to make device.map.
2. Make GRUB menu
`update-grub`
Make sure `/boot/grub/grub.cfg` points to new partition. Otherwise umount old partition many times until mount will not show it (yes, grub is **broken**!).

### More tips
#### Copy Linux partitions with Rsync
##### (save as /usr/local/bin/rshost)
```
#!/bin/sh
rsync -aUHP --delete "$@"
```
#### Grub setup for EFI (and LVM)
1. Create FAT16 or FAT32 on EFI partition
2. mount correct /boot and /boot/efi (or use --boot-directory, --efi-directory)
3. grub-install --target=x86_64-efi --bootloader-id=Name-Your-Entry
4. Tweak your EFI NVRAM with `efibootmgr` if needed (check `efivar`, `UEFITool` as well)
5. Check your `/etc/default/grub` (check correct `resume=UUID=` kernel boot option, [see more](https://github.com/midenok/stuff-linux/wiki/Hibernate-tips))
6. Turn on/off os-prober with `GRUB_DISABLE_OS_PROBER`. You must install `os-prober`. Check `/etc/grub.d/06_os-prober` to see how it builds GRUB menu, `linux-boot-prober` makes the string where root= option is taken from.
7. `GRUB_SAVEDEFAULT` doesn't work if your /boot is on LVM. It will nag you with `diskfilter writes are not supported` in GRUB menu
8. `update-grub`
9. Check if `update-grub` made correct `root=` and `set root` option:
```
grep 'menuentry\s\|linux\s\|set root' /boot/grub/grub.cfg |less -S
```
`root=/dev/dm-1` is ok for LVM! Later when you run `update-grub` under your final OS it will make better value for that (something like `root=/dev/mapper/vg1-root`).

10. Your initrd image must include lvm modules. Update it:
```
update-initramfs -c -kall
```
11. Update `fstab` on your new root.
12. BIOS must be set to boot from your EFI partition.

#### Check your grub menu
1. under root run `grub-emu`, it must be foreground
```
grub-emu; reset
```
2. set focus to running terminal
3. to close in another terminal:
```
killall -9 grub-emu
```
Yeah, it is hell buggy!

### Troubleshooting
#### /boot/grub/x86_64-efi/normal.mod not found

https://help.ubuntu.com/community/Grub2/Troubleshooting

1. Run`set`, it says **prefix** where it searches for `normal.mod`;
2. Run `ls` for that `prefix` value, check the contents of partition, find correct partition;
3. Set correct **prefix**;
4. Run `insmod /boot/grub/x86_64-efi/normal.mod`;
5. Run `normal`.

### Info
`grubx64.efi` contains all settings (**prefix**, etc). Use `grub-install` to update it. Only this file is needed on EFI partition. Other files are loaded from boot partition (see **prefix** ^^^).

`grub-install` changes EFI boot order. To restore boot order use `efibootmgr`.