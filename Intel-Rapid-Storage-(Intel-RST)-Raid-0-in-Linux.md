```
root@lian:~# dmraid -l
...
isw     : Intel Software RAID (0,1,5,01)
...
```
```
root@lian:~# dmraid -s
*** Group superset isw_bjedijgech
--> Subset
name   : isw_bjedijgech_Vortex
size   : 1875397120
stride : 256
type   : stripe
status : ok
subsets: 0
devs   : 2
spares : 0
```
That is inactive, `dmraid -si` prints the same, `dmraid -sa` prints nothing. That should be inactive as it controlled not by Linux, but by Intel RST controller.
```
root@lian:~# dmraid -rD
/dev/sda: isw, "isw_bjedijgech", GROUP, ok, 937703086 sectors, data@ 0
/dev/sdb: isw, "isw_bjedijgech", GROUP, ok, 937703086 sectors, data@ 0
```
