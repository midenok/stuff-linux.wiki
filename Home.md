# Installing and setting up Debian-based GNU/Linux
## Installation
### 1. Create boot USB flash
1. Download ISO images. Lubuntu Daily [classic text install](http://cdimage.ubuntu.com/lubuntu/daily/current/) or [live graphic shell](http://cdimage.ubuntu.com/lubuntu/daily-live/current/) would be fine. As well as [latest stable](http://cdimage.ubuntu.com/lubuntu/releases/) ISOs.
2. Put several of them on USB by following [this](http://www.pendrivelinux.com/boot-multiple-iso-from-usb-via-grub2-using-linux/) recipe. Though, don't rename them as this recipe suggests. Just fix your [grub.cfg](https://raw.githubusercontent.com/midenok/linux/master/install/grub.cfg). Note, that `initrd` image file name and kernel location differ from release to release. So, you need to check inside ISO whether your settings are correct!
3. Remember, that KMS doesn't work with NVidia GeForce, so on Live you will get blank screen at once! You may try to run Live by putting kernel boot option `nomodeset` or use Alternate CD (classic text install). If you intend to use Live, put `nomodeset` in `grub.cfg` now. Though, I didn't check if it will work with `nomodeset` at all...
4. Put [fix.sh](https://github.com/midenok/linux/blob/master/install/fix.sh) into your USB flash root. Since April 2014' or erlier due to a [bug](https://bugs.launchpad.net/ubuntu/+source/ubiquity/+bug/1317506) in Ubiquity you will not be able to use .iso image during installation. Even mounting it into /cdrom will not help because installation process will gracefully unmount it you (I remember that some time ago it worked but now it don't!).

### 2. Install from USB flash
1. Boot into your USB flash, select appropriate CD from Grub menu. Remember about aforementioned KMS and NVidia GeForce conflict for Live CDs.
2. Proceed installation steps until CD-ROM detect failure.
3. Switch into console ([Alt+F2]), mount your USB flash device into `/mnt`, run `/mnt/fix.sh`.
4. Switch back to installation, repeat step for CD-ROM detect -- it should succeed!
5. Continue installation proccess. When it will ask you to unmount `/mnt` answer 'No'.

#### Recommended partition sizes (Desktop):
* root: 2G
* /usr: 40G
* /var: 3.5G

## Uninstall packages
```
command-not-found \
bash-completion \
apparmor \
appstream \
casper \
update-notifier \
update-notifier-common \
ubuntu-advantage-tools \
whoopsie \
libwhoopsie
```

## Install packages
### Common
```
ara
ascii
bc
debsums
diffutils
fbset
file
hdparm
konwert
less
lftp
locales
locate
makedev
mc
most
nfs-kernel-server
openssh-client
openssh-server
parted
patchutils
pciutils
rar
resolvconf
rsync
screen
smartmontools
sudo
tcpdump
tofrodos
unrar
whois
xclip
xsel
zip
```
#### R.I.P.
```
dog
gnu-fdisk
unit
```
### Desktop
```
firefox
chrome
skype
smplayer
vlc
sim
psi
gimp
wireshark
```

### KDE
```
krusader
kompare
kdiff3
knemo
kwin-addons
```

#### KDE (old)
```
kicker-applets-kde3
```

### Devel
```
kdevelop
kdesvn
kscope
Oxygen
Komodo
```

### Touchscreen
```
cellwriter
```

## Configuration
### Base system
#### motd
```
Hello!
```
#### remove login distractors
```bash
d=/etc/update-motd.d
for f in 00-header 10-help-text 50-motd-news 91-release-upgrade
do
    dpkg-divert --divert "$d/#$f" --rename $d/$f
done
```

#### sysctl.conf
```
vm.oom_kill_allocating_task = 1
kernel.print-fatal-signals = 1

# Disable IPv6:
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
```

#### limits.conf
Disable core generation:
```
*               soft    core            0
```

#### dhclient.conf
```
timeout 15;
retry 900;
reboot 5;
backoff-cutoff 0;
initial-interval 1;
```
#### sudoers
```
Defaults        env_reset,shell_noargs
%sudo ALL=(ALL) NOPASSWD: ALL
%admin ALL=(ALL) NOPASSWD: ALL
```
#### /etc/initramfs-tools/update-initramfs.conf
```
update_initramfs=no
```
You will have to enable this back when you really want to update initramfs, because command-line won't work neither.

#### Silent debconf
```
dpkg-reconfigure debcof
```
Choose **critical**.
#### Remove i386 in packages list
```
dpkg --remove-architecture i386
```
#### locale
1. compile needed locales:
```
dpkg-reconfigure locales
```
2. edit `/etc/default/locale`
```
LANG=en_US.UTF-8
LC_CTYPE=ru_RU.UTF-8
LC_COLLATE=ru_RU.UTF-8
LC_PAPER=ru_RU.UTF-8
LC_MEASUREMENT=ru_RU.UTF-8
```
https://wiki.debian.org/Locale#Standard
### Shell
#### BASH
```
shopt -s histappend
PROMPT_COMMAND="history -a;$PROMPT_COMMAND"
```
#### alias for update-alternatives
```
update-alternatives \
    --install /usr/bin/ua \
        ua \
        /usr/bin/update-alternatives 10 \
    --slave /usr/share/man/man1/ua.1.gz \
        ua.1 \
        /usr/share/man/man1/update-alternatives.1.gz
```

#### alias for systemctl
```
update-alternatives \
    --install /bin/sctl \
        sctl \
        /bin/systemctl 10 \
    --slave /usr/share/man/man1/sctl.1.gz \
        sctl.1 \
        /usr/share/man/man1/systemctl.1.gz
```
#### in `/etc/bash.bashrc`:
```
alias start='systemctl start'
alias stop='systemctl stop'
alias reload='systemctl reload'
alias restart='systemctl restart'
alias usctl='systemctl --user'
alias ustart='systemctl --user start'
alias ustop='systemctl --user stop'
alias ureload='systemctl --user reload'
alias urestart='systemctl --user restart'
```
### Xorg
#### `~/.config/user-dirs.dirs` and `/etc/xdg/user-dirs.defaults`
Replace this with something meaningful:
```
XDG_DESKTOP_DIR="$HOME/Desktop"
XDG_DOCUMENTS_DIR="$HOME/Documents"
XDG_DOWNLOAD_DIR="$HOME/Downloads"
XDG_MUSIC_DIR="$HOME/Music"
XDG_PICTURES_DIR="$HOME/Pictures"
XDG_PUBLICSHARE_DIR="$HOME/Public"
XDG_TEMPLATES_DIR="$HOME/.Templates"
XDG_VIDEOS_DIR="$HOME/Videos"
```
### Apps
#### /root/.aptitude/config
```
aptitude::ProblemResolver::SolutionCost "removals, canceled-actions";
```
##### alias for parallel-ssh
```
update-alternatives \
    --install /usr/bin/pssh \
        pssh \
        /usr/bin/parallel-ssh 10 \
    --slave /usr/share/man/man1/pssh.1.gz \
        pssh.1 \
        /usr/share/man/man1/parallel-ssh.1.gz \
    --slave /usr/bin/pscp \
        pscp \
        /usr/bin/parallel-scp \
    --slave /usr/share/man/man1/pscp.1.gz \
        pscp.1 \
        /usr/share/man/man1/parallel-scp.1.gz \
    --slave /usr/bin/prsync \
        prsync \
        /usr/bin/parallel-rsync \
    --slave /usr/share/man/man1/prsync.1.gz \
        prsync.1 \
        /usr/share/man/man1/parallel-rsync.1.gz \
    --slave /usr/bin/pslurp \
        pslurp \
        /usr/bin/parallel-slurp \
    --slave /usr/share/man/man1/pslurp.1.gz \
        pslurp.1 \
        /usr/share/man/man1/parallel-slurp.1.gz \
    --slave /usr/bin/pnuke \
        pnuke \
        /usr/bin/parallel-nuke \
    --slave /usr/share/man/man1/pnuke.1.gz \
        pnuke.1 \
        /usr/share/man/man1/parallel-nuke.1.gz
```
#### [KDE-setup](https://github.com/midenok/stuff-linux/wiki/KDE-setup)
### Misc (can be deprecated)
##### /etc/environment
```
# Suppress 'File descriptor leaked ...' spam
LVM_SUPPRESS_FD_WARNINGS=1
# Faster QT drawing (also install kde-config-qt-graphicssystem?)
QT_GRAPHICSSYSTEM=native
```


## Configuration tips
* It is highly recommended to limit Chrome memory usage
http://coldattic.info/shvedsky/pro/blogs/a-foo-walks-into-a-bar/posts/40y