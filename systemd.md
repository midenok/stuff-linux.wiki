```
systemctl --failed
```
service is unit
```
systemctl cat service
systemctl edit service
```
```
systemctl is-enabled service
```
```
systemctl poweroff
systemctl suspend
```
### logs from current boot
```
journalctl -b
```
### logs from unit
```
journalctl -u unit
```
