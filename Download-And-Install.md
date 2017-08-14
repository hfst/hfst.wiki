

For information on newest releases, see [release notes](https://github.com/hfst/hfst/releases) on our Github pages. We release packages more often for python API, see our [PyPI pages](https://pypi.python.org/pypi/hfst/) for up-to-date situation.


## Morphologies, hyphenators and spellers

The ready-compiled morphological, hyphenation and spell transducers and scripts are still available on our old [Sourceforge download pages](https://sourceforge.net/projects/hfst/files/).


## Installing HFST from source

The easiest way to get source files of HFST libraries and tools is to download them as tarballs from the [Github download page](https://github.com/hfst/hfst/releases).

If you want to use our [Github repository](https://github.com/hfst)[Github repository]] instead, you can [clone](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository) it.

For information on installation, see HFST [README](https://github.com/hfst/hfst#helsinki-finite-state-technology-library-and-application-suite).


## Installing HFST to Mac OS X

Up-to-date, statically linked universal binaries for HFST command line tools are available via Apertium on their [web pages](http://apertium.projectjj.com/osx/nightly/).
Extract either file =hfst-latest.7z= or =hfst-latest.zip= and go to folder =hfst/bin/= where the binaries are located. For python bindings, see [here](https://pypi.python.org/pypi/hfst).


---++ Installing HFST to Windows

Up-to-date, statically linked executables for HFST command line tools are available via Apertium on their [web pages](http://apertium.projectjj.com/win32/nightly/).
Extract either file =hfst-latest.7z= or =hfst-latest.zip= and go to folder =hfst/bin/= where the executables are located. For python bindings, see [here](https://pypi.python.org/pypi/hfst).


---++ Installing HFST to Linux

The latest stable debian packages are distributed as part of Apertium on their [web pages](http://apertium.projectjj.com/apt/nightly/pool/main/h/hfst/).
There are five kinds of packages (examples given for version 3.12.2):

| *name* | *description* | *dependencies on other hfst packages* |
| hfst | hfst command line tools and their man pages | libhfst48 |
| libhfst48-dev | header files of hfst library | libhfst48 |
| libhfst48 | the hfst library | none |
| python-libhfst | python version 2 bindings for hfst library | libhfst48 |
| python3-libhfst | python version 3 bindings for hfst library | libhfst48 |


The package naming convention is <verbatim>{PACKAGE}_{RELEASE}~{REVISION}-{DEBIAN_VERSION}_{ARCHITECTURE}.deb</verbatim>


For example, the package <verbatim>hfst_3.12.2~r3256-0ubuntu1~trusty1_amd64.deb</verbatim>


is an =hfst= package, release =3.12.2= which corresponds to revision =3256= (revision numbers are based on git repository being accessed via svn), for Debian version =0ubuntu1~trusty1= for a =64-bit= operating system.

The command <verbatim>lsb_release -a</verbatim>


helps you to find the right package. It will e.g. print something like

<verbatim>
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 16.04.2 LTS
Release:        16.04
Codename:       xenial
</verbatim>


In the example case, the line =Codename= shows that the right package is of form =*~xenial*.deb=.

The command =file= =/usr/bin/file= is one way to check whether your system is 64-bit or 32-bit. It will print something like:

<verbatim>
/usr/bin/file: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked ...
</verbatim>


In the above case, a package ending in =amd64= is the right choice.

Packages can be installed with =dpkg=:

<verbatim>
dpkg --install libhfst48_***.deb
dpkg --install libhfst48-dev_***.deb
dpkg --install hfst_***.deb
dpkg --install python-libhfst_***.deb
dpkg --install python3-libhfst_***.deb
</verbatim>