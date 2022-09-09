### Parallel build
```
export DEB_BUILD_OPTIONS='parallel=16'
fakeroot debian/rules binary
```
[More ways to build](https://askubuntu.com/questions/337093/how-to-run-parallel-make-with-debuild/1428469#1428469)