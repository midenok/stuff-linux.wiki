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

#### Links:
* [Chapter 4. Required files under the debian directory](https://www.debian.org/doc/manuals/maint-guide/dreq.en.html)