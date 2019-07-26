### Configure
#### Generate new xorg.conf
```
Xorg -configure
mv /root/xorg.conf.new /etc/X11/xorg.conf
```
#### Modify it for NVidia
```
nvidia-xconfig --nvidia-xinerama-info --use-edid --flip --composite --render-accel
```
Run nvidia-settings and configure, then save to xorg.conf (it will update Model names).
#### Fix GLX
```
cd /usr/lib/xorg/modules/
dpkg-divert --divert `pwd`/libglx.so.dist --rename `pwd`/libglx.so
update-alternatives --install `pwd`/libglx.so libglx.so `pwd`/libglx.so.390.87 10
```
#### Links
Configure rotation and screen position:
* https://download.nvidia.com/XFree86/Linux-x86_64/390.87/README/configtwinview.html
### Tips
From [here:](http://askubuntu.com/questions/63977/policykit-is-not-initialised-in-custom-xsession-launched-via-lightdm)
```
#! /bin/bash
ck-launch-session dbus-launch compiz &
ck-launch-session dbus-launch gnome-settings-daemon &
ck-launch-session dbus-launch docky &
ck-launch-session dbus-launch synapse
```

##### The Session file

Place this under `/usr/share/gnome-session/sessions` and name it `docky.session`

```
[GNOME Session]
Name=Neither Ubuntu nor Gnome
Required=windowmanager;panel;filemanager;
Required-windowmanager=compiz
Required-panel=docky
Required-filemanager=nautilus
DefaultApps=gnome-settings-daemon;synapse;
```