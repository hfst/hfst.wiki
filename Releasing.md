
# Making a new release of HFST

  * [[HFST Git repository|Releasing#hfst-git-repository]]
  * [[Git release and source tarball|Releasing#git-release-and-source-tarball]]
  * [[Debian packages|Releasing#debian-packages]]
  * [[Windows release|Releasing#windows-release]]
  * [[Mac OSX release|Releasing#mac-osx-release]]
  * [[Python bindings|Releasing#python-bindings]]
    * [[Source distribution|Releasing#source-distribution]]
    * [[Linux|Releasing#linux]]
      * [[Prerequisites for Linux|Releasing#prerequisites-for-linux]]
      * [[Generating the distribution for Linux|Releasing#generating-the-distribution-for-linux]]
    * [[Windows|Releasing#windows]]
      * [[Prerequisites for Windows|Releasing#prerequisites-for-windows]]
      * [[Generating the distribution for Windows|Releasing#generating-the-distribution-for-windows]]
      * [[Bugfixes|Releasing#bugfixes]]
    * [[Mac OSX|Releasing#mac-osx]]
    * [[Update documentation|Releasing#update-documentation]]
    * [[Python API documentation|Releasing#python-api-documentation]]
  * [[Check changes in the ABI|Releasing#check-changes-in-the-abi]]
  * [[LGPL release with libhfst, python and openfst back-end|Releasing#lgpl-release-with-libhfst-python-and-openfst-back-end]]
  * [[Morphologies|Releasing#morphologies]]

---

At [Github releases](https://github.com/hfst/hfst/releases), offer

  * source package: `hfst-x.y.z.tar.gz`
  * minimal lgpl-licensed source package: `libhfst-x.y.z.tar.gz` (?)

At [Python Packaging index](https://pypi.python.org/pypi/hfst/), offer

 * source package
 * 64 bit manylinux bindings for python versions 3.5 and 3.6 for Linux
 * 32 bit bindings for python versions 2.7(?), 3.5 and 3.6 for Windows
 * 32/64 bit bindings (universal binaries) for python versions 2.7(?), 3.4, 3.5 and 3.6 for Mac OS X

Note:

  * TODO: Decide which python versions to support. Maybe just 3.5 and 3.6?
  * TODO: Do we need 32 bit manylinux bindings?
  * 64 bit python isn't recommended for Windows, so we offer just 32 bit bindings.
  * Universal binaries are easy to generate, so we offer both 32 and 64 bit bindings for OS X.

At [Github download directory](https://hfst.github.io/downloads/index.html), offer

 * a package for checking command line tools, hfst-ospell and morphologies on taito: `check-hfst-x.y.z.tar.gz`

[Debian packages](http://apertium.projectjj.com/apt/nightly/pool/main/h/hfst/) for HFST, including python bindings (for python 2 and 3), are released via Apertium.
Binaries for [Windows](http://apertium.projectjj.com/win32/nightly/) and [Mac](http://apertium.projectjj.com/osx/nightly/), not including python bindings, are also released via Apertium.


## HFST Git repository

The files to change when releasing are `configure.ac` and `lgpl-release/configure.ac` (in 12 places, notice the `LONGVERSION`)
and `libhfst/src/Makefile.am` where you have to change the value of `libhfst_la_LDFLAGS`.

Also change the version number in `python/setup.py`, `python/hfst/__init__.py` and `python/pypi/setup.py`
(`python/pypi/hfst/__init__.py` is copied from `python/hfst/__init__.py`) if you are releasing the python bindings.
At least in the beginning, we use four-digit numbering scheme for PyPi python bindings, so HFST release x.y.z
has a corresponding python bindings release x.y.x.0. We can then offer further python releases x.y.z.1, x.y.z.2
and so on without the need to make a new HFST release every time.

Firstly ensuring that everything is in place and seemingly workable, execute on HFST machine:

<nowiki>
    
    # make clean
    # autoreconf -i
    # ./configure --enable-all-tools --with-readline --enable-fsmbook-tests
    make
    make check
    # make dist will fail unless file NEWS has changed, so first add
    # "Noteworthy changes in X.Y.Z: todo" or something like that to NEWS
    make dist
    
</nowiki>

Copy the tarball to `taito-shell` and execute there

<nowiki>
    
    rm -fR hfst-installation
    mkdir hfst-installation
    rm -fR hfst-x.y.z
    tar -xzvf hfst-x.y.x.tar.gz
    cd hfst-x.y.z
    
</nowiki>

Then compile HFST as said on page [[CSCInstallation]]. If there are no errors, you can make a release.

Assuming everything is in place, update `NEWS` and `ChangeLog` with info about the purpose of this release.
The `NEWS` file shall contain human-readable summary of the major changes since last release (if there are no major changes, do not bother yourself with releasing.
The `ChangeLog` is nearly machine-readable file of all changes in all of the files in the source tree. In git you can create it with `git log --oneline --decorate [--color]` Commit these to trunk.

(C++11 and gcc 5 issue: https://gcc.gnu.org/onlinedocs/libstdc++/manual/using_dual_abi.html)


## Git release and source tarball

[Tag](https://git-scm.com/book/en/v2/Git-Basics-Tagging) the release version:

<nowiki>
    
    git tag -a v3.15.0 -m "Release 3.15.0"
    git push origin v3.15.0
    
</nowiki>

to [make a release](https://help.github.com/articles/creating-releases/) in github.


Also copy the distribution tarball to github as well as the LGPL version containing just openfst back-end and python bindings
(described at the bottom of this page).

Copy the release information in `NEWS` to github.


## Debian packages

Debian packages for hfst and python bindings are released as part of Apertium.

## Windows release

Command line tools are released as part of Apertium.

## Mac OSX release

Command line tools are released as part of Apertium.


## Python bindings

See instructions on [Python Packaging ](https://packaging.python.org) and [MacPython](https://github.com/MacPython/wiki/wiki/Spinning-wheels) pages.

Python bindings can be released more often than there are new releases of HFST, just update the fourth digit of the release (`version` in file `python/pypi/setup.py` and `__version__` in `python/hfst/__init__.py`).
When there is again a new release of HFST available, update also the other numbers and set the fourth number to zero.

Also update `README.rst`, if needed. PyPI does not allow README file to be edited without making a new release (see discussion [here](https://github.com/pypa/warehouse/issues/2170)), so be careful with typos and such...

### Source distribution

On HFST machine, go to `python/pypi` directory and copy HFST C++ source files (make sure that you have a fresh version of flex/yacc-generated cc files):

<nowiki>
    
    ./copy-files.sh
    
</nowiki>

Edit the version number in `setup.py` and `hfst/__init__.py`, if needed.

Make sure that `libhfst.py` is up-to-date:

<nowiki>
    
    python3 setup.py build_ext --inplace
    
</nowiki>

Then create a source distribution

<nowiki>
    
    python3 setup.py sdist
    
</nowiki>

Test that it works

<nowiki>
    
    cd dist
    tar -xzvf hfst-x.y.z.wb0.tar.gz
    cd hfst-x.y.z.wb0
    python3 setup.py build_ext --inplace
    
</nowiki>

(Create the following file named `.pypirc` under `$HOME` or %USERPROFILE% on windows. This needs to be done only once.)

<nowiki>
    
    [distutils]
    index-servers =
        pypi
        testpypi
    
    [pypi]
        username: USERNAME

    [testpypi]
        repository: https://test.pypi.org/legacy/
        username: USERNAME
    
</nowiki>

Then release a source distribution (you may have to disable keyring with `keyring --disable` to get rid of error messages and warnings from twine)

<nowiki>
    
    twine upload -r [ pypi | testpypi ] dist/hfst-x.y.z.wb0.tar.gz
    
</nowiki>

Check that it works

<nowiki>
    
    [sudo [-H]] python3.4 -m pip install [-i https://test.pypi.org/legacy/] [--upgrade] hfst
    
</nowiki>

**OLD INFORMATION BEGINS**

(Create the following file named `.pypirc` under `$HOME` or %USERPROFILE% on windows. This needs to be done only once.)

<nowiki>
    
    [distutils]
    index-servers =
      pypi
        pypitest
    
    [pypi]
    repository=https://pypi.python.org/pypi
    
    [pypitest]
    repository=https://testpypi.python.org/pypi
    
</nowiki>

(Register package to !PyPi. This needs to be done only once. If you have done this already, you can skip this step.)

<nowiki>
    
    twine register -r [ pypi | pypitest ] dist/hfst-x.y.z.wb0.tar.gz
    
</nowiki>

Then release a source distribution

<nowiki>
    
    twine upload -r [ pypi | pypitest ] dist/hfst-x.y.z.wb0.tar.gz
    
</nowiki>

Check that it works

<nowiki>
    
    [sudo [-H]] python3.4 -m pip install [-i https://testpypi.python.org/pypi] [--upgrade] hfst
    
</nowiki>

**OLD INFORMATION ENDS**

### Linux

#### Prerequisites for Linux

  * [docker](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04) 
  * [docker image for manylinux1_x86_64](https://github.com/pypa/manylinux) (or manylinux2010_x86_64 for Python v3.10)
  * [auditwheel](https://pypi.org/project/auditwheel/) (included in the docker images)

After installing docker, change the default directory `/var/lib/docker` to a directory that contains more space (for the time being, it is `/tmp/docker`) in configuration file `/lib/systemd/system/docker.service` for installing manylinux images. See instructions [here](https://linuxconfig.org/how-to-move-docker-s-default-var-lib-docker-to-another-directory-on-ubuntu-debian-linux) (NOTE: option `-g` is replaced by `--data-root`). It seems that readline is the only dependency that needs to be disabled from the wheel so that it conforms to [PEP513](https://www.python.org/dev/peps/pep-0513/). Auditwheel renames the whl packages and checks that PEP513 is obeyed.

#### Generating the distribution for Linux

Go to `python/pypi` directory and copy HFST C++ source files (make sure that you have a fresh version of flex/yacc-generated cc files) with `./copy-files.sh`. As the docker image does not have swig, go to parent directory `python` and generate and copy the wrappers with

<nowiki>
    
    (touch libhfst.i)
    python3 setup.py build_ext --inplace
    cp libhfst_wrap.cpp pypi/
    cp libhfst.py pypi/
    
</nowiki>

Start docker image in another terminal with `sudo docker run -it quay.io/pypa/manylinux1_x86_64`. Make a directory `pypi` in the container. Check the id of the container in the original terminal with `sudo docker ps`. Then copy the files to the container by running in directory `python/pypi` the command `sudo docker cp . CONTAINER_ID:/pypi/`. Then in the directory `pypi` of docker container, run

<nowiki>
    
    /opt/python/cp35-cp35m/bin/python setup.py bdist_wheel --no-readline
    
</nowiki>

Then, in the Docker container, `auditwheel repair *-linux_x86_64.whl` and `auditwheel show *-manylinux1_x86_64.whl` to make sure PEP513 is followed.

Then, in normal mode, `twine check *-manylinux1_x86_64.whl`.

After the wheel is available in (test)pypi, test it with `pip install hfst` in [CSC notebooks](https://notebooks.csc.fi).

### Windows

#### Prerequisites for Windows

  * [Git Bash shell](https://git-scm.com/download/win).
  * [Flex and Bison for windows](https://sourceforge.net/projects/winflexbison/).
  * [swig](http://swig.org/download.html). Swig defines `ssize_t` differently from msvc compiler, so you have to change it in python files `PythonNN-32\include\pyconfig.h`:

<nowiki>
    
    //typedef _W64 int ssize_t;
    typedef long ssize_t; // CHANGED: HFST
    
</nowiki>

Windows x86-64 executable installers for different python versions can be fetched from (python official pages)[https://www.python.org/downloads/windows/).
You have to upgrade pip, setuptools and wheel:

<nowiki>
    
    "C:\Program Files (x86)\Python36-32\python.exe" -m pip install [pip|setuptools|wheel] --upgrade
    
</nowiki>

C++ compilers and toolkits can also be fetched from (python official pages)[https://wiki.python.org/moin/WindowsCompilers).
For python 3.5: install 'Microsoft Visual C++ Build Tools 2015' (-> 2017), check 'Win 8.1 SDK' and 'Win 10 SDK'.
(VC15++: header files `OAIdl.h:473` and `propidlbase.h:319` contain variables named `bool`, they must be changed to `bool_`.)

Python 2.7: First install [Microsoft Visual C++ 2008 SP1 Redistributable Package (x64)](https://www.microsoft.com/en-us/download/details.aspx?id=2092) and then
[Microsoft Visual C++ Compiler for Python 2.7](https://www.microsoft.com/en-us/download/details.aspx?id=44266). NOTE: the compiler does not support C++11 standard!

Twine (via `/c/PythonNN/python.exe -m pip install twine`, installed by default to `/c/PythonNN/Scripts/twine.exe`). See instructions about creating a `.pypirc` file above.

#### Generating the distribution for Windows

Run `Git` `Bash` shell and pull the latest version. Make sure you have frech cc and hh files generated from flex/yacc files by running
`./compile-parsers-win.sh` in folder `libhfst/src/parsers`. Add directory where you have `win_flex.exe` and `win_bison.exe` to
`PATH` before running the script (`export PATH="$PATH:/c/Program Files (x86)/win_flex_bison-latest"`).

Go to directory `python/pypi` and copy everything needed for a pypi distribution with `copy-files-win.sh`.

Run also Visual C++ command prompt:

 * for python3.4 wheel, open `Windows SDK 7.1 Command Prompt`
 * for python3.5 and higher, use `x86 Native Tools Command Prompt for VS 2017`
 * for python2.7, use `Visual C++ 2008 64-bit Command Prompt`

In VC command prompt, make a directory for compiling the bindings, e.g. `C:/Users/USERNAME/pypi`. In Git Bash Shell in the pypi directory, copy the files with `cp -R * /c/Users/USERNAME/pypi/`.

In VC Command Prompt, add swig to path

<nowiki>
    
    PATH=%PATH%;C:\Program Files (x86)\swigwin-3.0.12
    
</nowiki>

and run pypi setup file (to generate the bindings and check that everything compiles well)

<nowiki>
    
    "C:\Program Files (x86)\Python36-32\python.exe" setup.py build_ext --inplace --generate-wrapper
    
</nowiki>

Then perform the tests in `Git` `Bash` shell in directory `hfst/python/pypi/test`:

<nowiki>
    
    export PATH="$PATH:/c/Program Files (x86)/Python36-32"
    ./test.sh --python python.exe --pythonpath /c/Users/USERNAME/pypi/
    
</nowiki>

If they pass, create the distribution in Visual C++ command prompt and install it:

<nowiki>
    
    "C:\Program Files (x86)\Python36-32\python.exe" setup.py bdist_wheel
    "C:\Program Files (x86)\Python36-32\python.exe" -m pip install [--upgrade] dist\hfst-3.15.0.0b0-cp36-cp36m-win32.whl
    
</nowiki>

If it works in your python interpreter, upload it to pypi (in Visual C++ command prompt, git bash shell doesn't work properly):

<nowiki>
    
    "C:\Program Files (x86)\Python36-32\Scripts\twine.exe" upload hfst-3.15.0.0b0-cp36-cp36m-win32.whl
    
</nowiki>

Test that everything works by installing the newly uploaded wheel again:

<nowiki>
    
    "C:\Program Files (x86)\Python36-32\python.exe" -m pip uninstall hfst
    "C:\Program Files (x86)\Python36-32\python.exe" -m pip install --upgrade hfst
    
</nowiki>

(TODO?: Include `MSVCP140.DLL` and `VCRUNTIME140.DLL` from
`C:\Program Files (x86)\Microsoft Visual Studio\2017\BuildTools\VC\Redist\MSVC\14.10.25017\onecore\x86\Microsoft.VC150.CRT`.)

#### Bugfixes

If you get an error like

<nowiki>
    
    error: Microsoft Visual C++ 9.0 is required (Unable to find vcvarsall.bat). Get it from http://aka.ms/vcpython27
    error: Microsoft Visual C++ 14.0 is required. Get it with "Microsoft Visual C++ Build Tools": http://landinghub.visualstudio.com/visual-cpp-build-tools
    
</nowiki>

run

<nowiki>
    
    SET DISTUTILS_USE_SDK=1
    SET MSSdk=1
    
</nowiki>

The following warning should be fixed:

<nowiki>
    
    C:\PythonNN\lib\site-packages\wheel\pep425tags.py:77: RuntimeWarning: Config variable 'Py_DEBUG' is unset, Python ABI tag may be incorrect
      warn=(impl == 'cp')):
    
</nowiki>


### Mac OSX

On Mac machine, go to `python/pypi` directory and copy HFST C++ source files (make sure that you have a fresh version of flex/yacc-generated cc files)

<nowiki>
    
    ./copy-files.sh
    
</nowiki>

Then create the wheel (make sure you have installed fresh versions of `pip`, `setuptools` and `wheel` for the version of python you are using) and upload it

<nowiki>
    
    python3.4 setup.py bdist_wheel
    twine upload -r pypitest hfst-x.y.z.wb0-cp34-cp34m-macosx_10_7_x86_64.whl
    
</nowiki>

and test that it works

<nowiki>
    
    [sudo [-H]] python3.4 -m pip install -i https://testpypi.python.org/pypi hfst
    
</nowiki>

### Update documentation

Create a `.zip` file and upload it to http://pythonhosted.org/hfst.


### Python API documentation

In hfst repository:

<nowiki>
    
    cd path/to/hfst/python/doc
    doxygen Doxyfile
    cd html
    cp -R * /path/to/hfst.github.io/python/
    # add, commit and push to github
    
</nowiki>

## Check changes in the ABI

The relevant policy is https://www.debian.org/doc/debian-policy/ch-sharedlibs.html section 8.1 paragraph 4.

Dump the symbols from earlier and newer revision for comparison:

<nowiki>
    
    nm -DgC ./libhfst/src/.libs/libhfst.so.NN.0.0 | grep -vi vtable | perl -wpne 's/^\w+\s+\w+\s+//;' | sort > /tmp/hfst-REV_NN.nm
    
</nowiki>

Repeat for earlier revision (=/usr/local/lib/libhfst.so.MM.0.0), diff, find relevant removals and replacements.

## LGPL release with libhfst, python and openfst back-end

Copy a fresh dist package in directory `scripts` and then run in the `scripts` directory

<nowiki>
    
    ./make-libhfst-package hfst-x.y.z.tar.gz ../lgpl-package
    
</nowiki>


## Morphologies
    
    #!/bin/sh
    
    # This script downloads and installs HFST morphologies and acompanying scripts
    # Requires HFST installation, wget, tar, make, install
    # Author: Martin Matthiesen, CSC based on a script by Erik Axelson
    
    
    # Base URL for download
    DOWNLOAD_URL=http://sourceforge.net/projects/hfst/files/morphological-transducers
    
    # Languages to install
    LANGUAGES="english finnish french german italian omorfi swedish turkish"
    
    # Determine HFST_ROOT
    if ( which hfst-lookup >& /dev/null ) then
        HFST_LOOKUP=`which hfst-lookup`
            HFST_ROOT=`dirname $HFST_LOOKUP|sed 's%/bin$%%'`
    	else
    	    echo hfst-lookup not found, is hfst installed? Aborting.
    	        exit 1
    		fi
    
    
    # Set download directory
    TEMP_DIR=/tmp/hfst
    mkdir -p $TEMP_DIR
    cd $TEMP_DIR
    
    echo Morphology installer
    echo This script installs the hfst morphologies for the languages: $LANGUAGES
    echo
    echo Installing using prefix $HFST_ROOT
    echo Downloading to and installing from  $TEMP_DIR
    echo
    echo Hit enter to continue, CTRL-C to stop.
    read
    
    
    # Get, extract and install morphologies
    for LANG in $LANGUAGES; do
        PACKAGE=hfst-$LANG-installable.tar.gz;
            PACKAGE_DIR=`basename $PACKAGE .tar.gz`;
    
        # Get package if it does not exist
            echo "### Getting $PACKAGE (if needed)..."
    	    if !([ -f $PACKAGE ]) then
    	       wget $DOWNLOAD_URL/$PACKAGE;
    	           fi
    
        # Unpack if not done earlier
            echo "### Unpacking $PACKAGE (if needed)..."
    	    if !([ -f $PACKAGE_DIR/Makefile ]) then
    	       tar -xzvf $PACKAGE;
    	           fi
    
        # Install to HFST_ROOT
            echo "### Installing $PACKAGE ..."
    	    if ! (make -C $PACKAGE_DIR install prefix=$HFST_ROOT); then
    	       echo "### ERROR ###: Error in installing "$LANG to $HFST_ROOT;
    	           fi
    		   done
    
</nowiki>