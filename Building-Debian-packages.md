### Parallel build, binary-only, disable tests
```
export DEB_BUILD_OPTIONS='parallel=16 nocheck'
fakeroot debian/rules binary-arch
```
[More ways to build](https://askubuntu.com/questions/337093/how-to-run-parallel-make-with-debuild)

[DEB_BUILD_OPTIONS man page](https://man7.org/linux/man-pages/man1/dpkg-buildpackage.1.html)