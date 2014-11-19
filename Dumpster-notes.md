Trinity upgrade:
```
dpkg --get-selections|grep kde3|grep install|(while read a b; do echo $a;done) > kde3_installed.txt
cp kde3_installed.txt trinity_install.txt
cat trinity_install.txt |while read pkg;do apt-cache show $pkg &> /dev/null && echo $pkg;done > real_install.txt
cp kde3_installed.txt kde3_uninstall.txt
diff -u trinity_install.txt real_install.txt
(edit kde3_uninstall according to diff)
cat kde3_uninstall.txt |while read a;do echo $a-;done > packages.txt
```