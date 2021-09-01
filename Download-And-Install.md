  * [[Download and install HFST|Download-And-Install#download-and-install-hfst]]
    * [[Installing HFST to Mac OS X|Download-And-Install#installing-hfst-to-mac-os-x]]
    * [[Installing HFST to Windows|Download-And-Install#installing-hfst-to-windows]]
    * [[Installing HFST to Linux|Download-And-Install#installing-hfst-to-linux]]
    * [[Installing HFST from source|Download-And-Install#installing-hfst-from-source]]
    * [[Morphologies, hyphenators and spellers|Download-And-Install#morphologies-hyphenators-and-spellers]]

# Download and install HFST

For information on newest releases, see [release notes](https://github.com/hfst/hfst/releases) on our Github pages.

Note that hfst-ospell is a separate tool and can be installed as told [here](https://github.com/hfst/hfst-ospell/wiki/Download-And-Install). Python interface can be installed as told on separate [wiki pages](https://github.com/hfst/python/wiki).

## Installing HFST to Mac OS X

Up-to-date, statically linked universal binaries for HFST command line tools are available via Apertium on their [web pages](http://apertium.projectjj.com/osx/nightly/).
Extract either file hfst-latest.7z or hfst-latest.zip and go to folder hfst/bin/ where the binaries are located.


## Installing HFST to Windows

Up-to-date, statically linked executables for HFST command line tools are available via Apertium on their [web pages](http://apertium.projectjj.com/win32/nightly/).
Extract either file hfst-latest.7z or hfst-latest.zip and go to folder hfst/bin/ where the executables are located.


## Installing HFST to Linux

The latest stable Debian packages for HFST library, command line tools as well as python interface are distributed as part of Apertium on their [web pages](http://apertium.projectjj.com/apt/nightly/pool/main/h/hfst/). If your system doesn't support Debian, you probably need to compile from [[source|Download-And-Install#installing-hfst-from-source]].

Use the script [install-nightly.sh](https://apertium.projectjj.com/apt/install-nightly.sh) to set up the repositories as sources so that apt-get knows about them:

    wget https://apertium.projectjj.com/apt/install-nightly.sh
    chmod ug+x install-nightly.sh
    sudo ./install-nightly.sh

Then install hfst:

    sudo apt-get install hfst

Check if the installation succeedeed:

    hfst-info

If you get `hfst-info: error while loading shared libraries: libreadline.so.6: cannot open shared object file: No such file or directory`, try to fix it with:

    cd /lib/x86_64-linux-gnu
    sudo ln -s libreadline.so.7.0 libreadline.so.6


## Installing HFST from source

The easiest way to get source files of HFST libraries and tools is to download them as tarballs from the [releases page](https://github.com/hfst/hfst/releases). If you want to get up-to-date version of HFST, you can use our [repository](https://github.com/hfst) instead by [cloning](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository) it. For more information on compilation and installation, see HFST [README](https://github.com/hfst/hfst#helsinki-finite-state-technology-library-and-application-suite).


## Morphologies, hyphenators and spellers

The ready-compiled morphological, hyphenation and spell transducers and scripts are still available on our old [Sourceforge download pages](https://sourceforge.net/projects/hfst/files/resources).
