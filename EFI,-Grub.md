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