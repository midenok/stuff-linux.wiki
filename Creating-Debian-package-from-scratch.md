1. Install `dh-make`;
1. Create directory in format `<package>-<version>`;
    * Debian policy manual states:
Package names must only consist of lower case letters, digits (0-9), plus (+) or minus (-) signs, and periods (.)
```
mkdir my-scripts-0.1
cd my-scripts-0.1
```
1. Run:
```
dh_make -i -y --createorig
```
1. Execute

#### Useful options:
##### -n, --native
Create  a  native Debian packages, i.e. do not generate a .orig archive, since it will be generated when building with dpkg-buildpackage.  ...

##### -i, --indep
Automatically set the package class to arch-independent binary, skipping the question.

#### Links:
* [Chapter 4. Required files under the debian directory](https://www.debian.org/doc/manuals/maint-guide/dreq.en.html)