## How to make snapshot of multiple partitions
For the purpose of making snapshot of whole vg it is possible to create vg inside lv. Does someone know any practical issues for such layered structure? Could I boot from inside inner volumes in vvg0?

    # lvdisplay 
    --- Logical volume ---
    LV Path                /dev/vg0/lv0
    LV Name                lv0
    VG Name                vg0
    LV UUID                E0cduJ-fbSA-PJBq-x4O2-pHgB-wJ2P-bq5TTP
    LV Write Access        read/write
    LV Creation host, time amidenkov, 2014-10-08 15:09:03 +0400
    LV Status              available
    # open                 0
    LV Size                139.73 GiB
    Current LE             35772
    Segments               1
    Allocation             inherit
    Read ahead sectors     auto
    - currently set to     256
    Block device           252:0

    # vgcreate vvg0 /dev/vg0/lv0 
    No physical volume label read from /dev/vg0/lv0
    Physical volume "/dev/vg0/lv0" successfully created
    Volume group "vvg0" successfully created

    # vgs
    VG   #PV #LV #SN Attr   VSize   VFree  
    vg0    1   1   0 wz--n- 139.73g      0 
    vvg0   1   0   0 wz--n- 139.73g 139.73g


It seems that there is no performance degradation:

    # iozone -s 40960 -r 4096 /dev/vg0/lv0                     
            Run began: Wed Oct  8 16:06:52 2014

            File size set to 40960 KB
            Record Size 4096 KB
            Command line used: iozone -s 40960 -r 4096 /dev/vg0/lv0
            Output is in Kbytes/sec
            Time Resolution = 0.000001 seconds.
            Processor cache size set to 1024 Kbytes.
            Processor cache line size set to 32 bytes.
            File stride size set to 17 * record size.
                                                                random  random    bkwd   record   stride                                   
                KB  reclen   write rewrite    read    reread    read   write    read  rewrite     read   fwrite frewrite   fread  freread
            40960    4096  737780 1195946  1534604  1640493 1601870 1276451 1574967  1309632  1543497  1021293  1080652 1264240  1617693

    # iozone -s 40960 -r 4096 /dev/vvg0/llv0
            Run began: Wed Oct  8 16:07:03 2014

            File size set to 40960 KB
            Record Size 4096 KB
            Command line used: iozone -s 40960 -r 4096 /dev/vvg0/llv0
            Output is in Kbytes/sec
            Time Resolution = 0.000001 seconds.
            Processor cache size set to 1024 Kbytes.
            Processor cache line size set to 32 bytes.
            File stride size set to 17 * record size.
                                                                random  random    bkwd   record   stride                                   
                KB  reclen   write rewrite    read    reread    read   write    read  rewrite     read   fwrite frewrite   fread  freread
            40960    4096  738751 1183506  1591483  1479240 1605388 1273348 1585753  1316699  1526979  1016681  1069591 1272839  1632124

    # bonnie -u root -d /tmp/lv0
    Using uid:0, gid:0.
    Writing a byte at a time...done
    Writing intelligently...done
    Rewriting...done
    Reading a byte at a time...done
    Reading intelligently...done
    start 'em...done...done...done...done...done...
    Create files in sequential order...done.
    Stat files in sequential order...done.
    Delete files in sequential order...done.
    Create files in random order...done.
    Stat files in random order...done.
    Delete files in random order...done.
    Version  1.97       ------Sequential Output------ --Sequential Input- --Random-
    Concurrency   1     -Per Chr- --Block-- -Rewrite- -Per Chr- --Block-- --Seeks--
    Machine        Size K/sec %CP K/sec %CP K/sec %CP K/sec %CP K/sec %CP  /sec %CP
    midenok    15712M   623  99 117945  19 59788   9  1104  98 140558  10 312.7   7
    Latency             17037us     288ms     259ms   44508us   10915us     569ms
    Version  1.97       ------Sequential Create------ --------Random Create--------
    midenok           -Create-- --Read--- -Delete-- -Create-- --Read--- -Delete--
                files  /sec %CP  /sec %CP  /sec %CP  /sec %CP  /sec %CP  /sec %CP
                    16 20879  27 +++++ +++ +++++ +++ 12267  91 +++++ +++ +++++ +++
    Latency             10690us    1030us    1022us    8759us     334us     171us
    1.97,1.97,midenok,1,1412765100,15712M,,623,99,117945,19,59788,9,1104,98,140558,10,312.7,7,16,,,,,20879,27,+++++,+++,+++++,+++,12267,91,+++++,+++,+++++,+++,17037us,288ms,259ms,44508us,10915us,569ms,10690us,1030us,1022us,8759us,334us,171us

    # bonnie -u root -d /tmp/llv0
    Using uid:0, gid:0.
    Writing a byte at a time...done
    Writing intelligently...done
    Rewriting...done
    Reading a byte at a time...done
    Reading intelligently...done
    start 'em...done...done...done...done...done...
    Create files in sequential order...done.
    Stat files in sequential order...done.
    Delete files in sequential order...done.
    Create files in random order...done.
    Stat files in random order...done.
    Delete files in random order...done.
    Version  1.97       ------Sequential Output------ --Sequential Input- --Random-
    Concurrency   1     -Per Chr- --Block-- -Rewrite- -Per Chr- --Block-- --Seeks--
    Machine        Size K/sec %CP K/sec %CP K/sec %CP K/sec %CP K/sec %CP  /sec %CP
    midenok    15712M   627  99 117401  19 59577   9  1105  98 139986  10 307.7   7
    Latency             13296us     259ms     271ms   46016us   14122us     570ms
    Version  1.97       ------Sequential Create------ --------Random Create--------
    midenok           -Create-- --Read--- -Delete-- -Create-- --Read--- -Delete--
                files  /sec %CP  /sec %CP  /sec %CP  /sec %CP  /sec %CP  /sec %CP
                    16 20758  26 +++++ +++ +++++ +++ 11240  93 +++++ +++ +++++ +++
    Latency              5144us    3268us     461us    5162us     145us     216us
    1.97,1.97,midenok,1,1412764146,15712M,,627,99,117401,19,59577,9,1105,98,139986,10,307.7,7,16,,,,,20758,26,+++++,+++,+++++,+++,11240,93,+++++,+++,+++++,+++,13296us,259ms,271ms,46016us,14122us,570ms,5144us,3268us,461us,5162us,145us,216us

### Setup OS disk

```
# parted /dev/sdc
GNU Parted 2.3
Using /dev/sdc
Welcome to GNU Parted! Type 'help' to view a list of commands.
(parted) mkpart
Partition name?  []?                                                      
File system type?  [ext2]? fat32
Start? 0cyl                                                               
End? 127cyl
(parted) mkpart                                                           
Partition name?  []?                                                      
File system type?  [ext2]?                                                
Start? 127cyl
End? 29186cyl
...
(parted) p free                                                           
Model: ATA KINGSTON SV300S3 (scsi)
Disk /dev/sdc: 240GB
Sector size (logical/physical): 512B/512B
Partition Table: gpt

Number  Start   End     Size    File system  Name  Flags
        17.4kB  1049kB  1031kB  Free Space
 1      1049kB  1044MB  1043MB
 2      1044MB  240GB   239GB
        240GB   240GB   598kB   Free Space

# pvcreate /dev/sdc2 
  Physical volume "/dev/sdc2" successfully created

# vgcreate vg1 /dev/sdc2 
  Volume group "vg1" successfully created

# Reserved 42Gb for snapshot volume
# lvcreate -L180g vg1 -n lv0
  Logical volume "lv0" created

# vgs vg1
  VG   #PV #LV #SN Attr   VSize   VFree 
  vg1    1   1   0 wz--n- 222.59g 42.59g

# pvcreate /dev/vg1/lv0 
  Physical volume "/dev/vg1/lv0" successfully created

# vgcreate vvg1 /dev/vg1/lv0
  Volume group "vvg1" successfully created

# lvcreate -l512 vvg1 -n root
  Logical volume "root" created

# lvcreate -l3072 vvg1 -n var
  Logical volume "var" created

# lvcreate -l10240 vvg1 -n usr
  Logical volume "usr" created

# vgname=vvg1; lvname=home; lvcreate -l$(vgdisplay -c $vgname| perl -anF: -e'print $F[15]') $vgname -n $lvname
```

#### Create LV that will use all free space
```
# vgname=vg1; lvname=lv0; lvcreate -l$(vgdisplay -c $vgname| perl -anF: -e'print $F[15]') $vgname -n $lvname
  Logical volume "lv0" created
```

#### Create snapshot of LV0
Better boot into different (not on LV0) OS first.
```
# lvcreate -l<size> -s /dev/vg1/lv0 -n lv1
```
Example:
```
lvcreate -l100%FREE -s /dev/vg01/lv01 -n lv01s
```
Note: now it doesn't work without more config (vg1 is now duplicate of vg0 with same UUID).
```
Not using device /dev/vg0/lv1 for PV YOUR-PV-UUID-...
PV prefers device /dev/vg0/lv0 because device name matches previous.
Cannot activate LVs in VG vg1 while PVs appear on duplicate devices.
```
To overcome same UUID problem you have to filter out one of the PVs (depending on which one you want to use):
```diff
--- /etc/lvm/lvm.conf
+++ /etc/lvm/lvm.conf
@@ -154,6 +154,7 @@ Hunk #1, /etc/lvm/lvm.conf devices {
@@ -163,7 +164,13 @@ Hunk #2, lvm/lvm.conf devices {
        # The syntax is the same as devices/filter. Devices rejected by
        # global_filter are not opened by LVM.
        # This configuration option has an automatic default value.
-       # global_filter = [ "a|.*|" ]
+       global_filter = [
+        "r|^/dev/mapper/vg1-lv1|",
+        "r|^/dev/vg1/lv1$|",
+        "r|^/dev/disk/by-id/dm-name-vg1-lv1$|",
+        "r|^/dev/dm-|",
+        "r|^/dev/disk/by-id/dm-uuid-LVM-|",
+        "a|.*|" ]

        # Configuration option devices/types.
        # List of additional acceptable block device types.
```
Check everything loaded correctly with `vgchange -ay`:
```
# vgchange -ay
  1 logical volume(s) in volume group "vg0" now active
  4 logical volume(s) in volume group "vg1" now active
  2 logical volume(s) in volume group "vg01" now active
  4 logical volume(s) in volume group "vg11" now active
```
Update initramfs for new lvm.conf (otherwise boot will fail):
```
update-initramfs -u -k all
```
or chroot first if you booted from other system.

#### Merge snapshot (rollback further LV0 changes after LV1 created)
Can be issued from LV1 OS but will apply on next reboot.
```
# lvconvert --merge /dev/vg1/lv1
```
#### Drop the snapshot (rollback any LV1 changes, keep LV0 changes)
Boot into different OS first.
```
# vgremove -f /dev/vvg1 # Make sure vvg1 is INSIDE lv1!
# lvremove -f /dev/vg1/lv1
```
### Links
* http://unix.stackexchange.com/questions/7122/does-lvm-impact-performance
* http://www.switchroot.com/how-to-rollback-a-lvm-volume-to-its-snapshot
* http://serverfault.com/questions/461385/how-to-find-the-physical-volumes-that-hold-a-logical-volume-in-lvm

## Raid notes
### Mount Synology volume
```
mdadm --assemble --force /dev/md0 /dev/sdb3
mount /dev/vg1/volume_1 /mnt
```
### View Raid status
```
cat /proc/mdstat
mdadm -D <raid_device>
mdadm -E <raid_node_device>
```
Example:
```
root@lian:~# cat /proc/mdstat
Personalities : [raid0] [linear] [multipath] [raid1] [raid6] [raid5] [raid4] [raid10]
md126 : active raid0 sda[1] sdb[0]
      937698304 blocks super external:/md127/0 128k chunks

md127 : inactive sda[1](S) sdb[0](S)
      4784 blocks super external:imsm

unused devices: <none>
root@lian:~# mdadm -D /dev/md126
/dev/md126:
         Container : /dev/md/imsm0, member 0
        Raid Level : raid0
        Array Size : 937698304 (894.26 GiB 960.20 GB)
      Raid Devices : 2
     Total Devices : 2

             State : clean
    Active Devices : 2
   Working Devices : 2
    Failed Devices : 0

        Chunk Size : 128K

Consistency Policy : none


              UUID : b280f840:64d9ef36:6f03a784:0d094c5d
    Number   Major   Minor   RaidDevice State
       1       8        0        0      active sync   /dev/sda
       0       8       16        1      active sync   /dev/sdb
root@lian:~# mdadm -E /dev/sda
/dev/sda:
          Magic : Intel Raid ISM Cfg Sig.
        Version : 1.0.00
    Orig Family : 73dd816b
         Family : 73dd816b
     Generation : 0000009f
  Creation Time : Unknown
     Attributes : All supported
           UUID : e60eda54:1a765d57:c2cc7796:ecc6e9d3
       Checksum : c12b2677 correct
    MPB Sectors : 1
          Disks : 2
   RAID Devices : 1

  Disk00 Serial : YG952300KC480BGN
          State : active
             Id : 00000000
    Usable Size : 937698304 (447.13 GiB 480.10 GB)

[Vortex]:
       Subarray : 0
           UUID : b280f840:64d9ef36:6f03a784:0d094c5d
     RAID Level : 0
        Members : 2
          Slots : [UU]
    Failed disk : 0
      This Slot : 0
    Sector Size : 512
     Array Size : 1875396608 (894.26 GiB 960.20 GB)
   Per Dev Size : 937698568 (447.13 GiB 480.10 GB)
  Sector Offset : 0
    Num Stripes : 3662884
     Chunk Size : 128 KiB
       Reserved : 0
  Migrate State : idle
      Map State : normal
    Dirty State : clean
     RWH Policy : off
      Volume ID : 1

  Disk01 Serial : YG952401WA480BGN
          State : active
             Id : 00000001
    Usable Size : 937698304 (447.13 GiB 480.10 GB)
```
### Make node device if it is deleted and raid is started
```
mknod /dev/md1 b 9 1
```