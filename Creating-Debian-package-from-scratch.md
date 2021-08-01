### Simplest way of creating Debian package for your scripts
1. Install **dh-make**;
1. Create directory in format `<package>-<version>`;
    * Debian policy manual states:

        > Package names must only consist of lower case letters, digits (0-9), plus (+) or minus (-) signs, and periods (.)

    E.g.:
    ```
    mkdir my-scripts-0.1
    cd my-scripts-0.1
    ```
1. Run:

    ```
    dh_make -i -y --createorig
    ```
1. Create `Makefile.pm` with following contents:
    ```
    use 5.010001;
    use ExtUtils::MakeMaker;

    # See lib/ExtUtils/MakeMaker.pm for details of how to influence
    # the contents of the Makefile that is written.
    WriteMakefile(
        NO_META => 1,
        NO_MYMETA => 1,
        EXE_FILES => [],
    );
    ```
    Put your scripts (paths relative to current dir) into `EXE_FILES` array.
1. Thats it! You already can build your package:

    ```
    fakeroot debian/rules binary
    ```

#### dh-make useful options:
##### -n, --native
Create  a  native Debian packages, i.e. do not generate a .orig archive, since it will be generated when building with dpkg-buildpackage.  ...

##### -i, --indep
Automatically set the package class to arch-independent binary, skipping the question.

### Configuring package with debconf
* `debian/packagename.templates` is question templates.
```
Template: packagename/somequestion
Type: string
Default: default value
Description: This question asks to enter some string:
```
* `debian/packagename.config` is shell script which should respond on `configure` and `reconfigure` argument by running debconf frontend:

```
. /usr/share/debconf/confmodule
```

and then issuing some debconf commands:

```
    db_version 2.0
    db_capb
    db_input medium packagename/somequestion || true
    db_go
    db_get packagename/somequestion
    db_stop
```
Each question template has a name (specified by `Template` directive) which is used in above example as `packagename/somequestion`.

See [man debconf-devel](https://manpages.debian.org/unstable/debconf-doc/debconf-devel.7.en.html) for details.

#### Notes
##### Reconfigure script is run under this environment:
```
DEBCONF_RECONFIGURE='1'
DEBIAN_HAS_FRONTEND='1'
DPKG_MAINTSCRIPT_ARCH='all'
DPKG_MAINTSCRIPT_NAME='config'
DPKG_MAINTSCRIPT_PACKAGE='packagename'
```

##### Templates can use variables:
```
Template: ca-certificates/enable_crts
Type: multiselect
Choices: ${enable_crts}
```
and in config script:
```
db_subst ca-certificates/enable_crts enable_crts "$CERTS_AVAILABLE"
```
That works only for Description and Choices fields (see SUBST in [man debconf-devel](https://manpages.debian.org/unstable/debconf-doc/debconf-devel.7.en.html)).

##### Purge current debconf settings for package
```
echo PURGE | debconf-communicate $packagename
```
##### List config files for package
```
dpkg-query -W -f='${Conffiles}' $packagename
```
### Links:
* [Chapter 4. Required files under the debian directory](https://www.debian.org/doc/manuals/maint-guide/dreq.en.html)
* [The right way to remove an obsolete conffile in a Debian package](https://raphaelhertzog.com/2010/10/07/the-right-way-to-remove-an-obsolete-conffile-in-a-debian-package/)
* [DpkgConffileHandling (obsolete, but helpful)](https://wiki.debian.org/DpkgConffileHandling)
* [man dpkg-maintscript-helper](https://manpages.debian.org/unstable/dpkg/dpkg-maintscript-helper.1.en.html)
* [man dh_installdeb](https://manpages.debian.org/buster/debhelper/dh_installdeb.1.en.html)