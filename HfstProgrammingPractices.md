NOTE: PART OF THIS CONTAINS OLD INFORMATION

# HFST Coding style and best common practices 

This file contains information on coding conventions, and guidelines for implementation. When contributing code to project, try to follow it whenever possible.

Warning, important while this file suggests best common practices for contributors, it isn't enforced, so you'll find tons of non-conformant code and documentation. When modifying broken code or documentation, you may either fix the whole file or just attempt to write more of the broken data to maintain uniformity.

## Coding style 

Coding style is not currently enforced, but it is suggested that authors follow or acknowledge GNU coding style guidelines and C++ coding style for C and C++ parts, SUN coding conventions for Java parts, PEP8 for python parts, and so on. But more important than following certain guidelines is being consistent.

The users of vim must use cindent with settings: cinoptions=>4,n-2,f2,{2,^-2,:2,=2,t0,(0,u0,w1,m1, and autoindent and file type indentation rules at all times.

The users of emacs should also turn on automatic indentation and disable the use of tabs for indentation. This is extremely tricky in C programming mode so pay close attention to it!

At the very least you must stick to maximum line length of 79 (80), and use some indentation with spaces.

## Version control usage

All changes should be commited to version control system, ideally one change at a time. Each commit must be accompanied by meaningful commit message summarising change(s) in English. Commit logs are collected to ChangeLog on each release using scripts, such as svn2cl. Good ChangeLog message conventions are detailed in the GNU coding style guidelines.

Do not commit anything that won’t pass make.

## Releasing

The following should be verified to be in order for a release to be made:

make check passes. Make check should be running all the unit tests and test scripts available.
make dist produces a distributable archive.
Generated documentation gets generated and is complete.
The archive is installable and make check passes in a local directory (./configure --prefix=$PATH_TO_LOCAL_DIR).
The archive is installable and make check passes in a clean chroot or machine without any previously installed HFST library.
The distributed tools are basically usable in the above-mentioned scenarios.
The library can be successfully linked to in order to produce a toy utility, eg. from HFST's API documentation
Making a release of hfst (same as any FLOSS project, basically) 
When a HFST source tree is considered stable and usable enough to inflict it upon wider audiences than the version control tree (which is meant for early adopters and testers who know things are segfaulting buggy concoctions over there), a certain number of upkeeping rituals needs to be done.

Firstly ensuring that everything is in place and seemingly workable:

    <nowiki>
    $ svn co https://svn.hfst.sourceforge.net/svnroot/hfst/trunk/hfst??? \
    hfst???-releasetest
    [...]
    $ cd hfst???-releasetest
    $ autoreconf -i
    $ ./configure
    $ make distcheck
    $ scp hfst???.tar.gz another-machine:.
    $ ssh another-machine
    $ tar zxvvf hfst???.tar.gz
    $ cd hfst???
    $ ./configure
    $ make
    $ make check
    $ sudo make install
    
    </nowiki>

Assuming everything is in place, update NEWS and ChangeLog with info about the purpose of this release. The NEWS file shall contain human-readable summary of the major changes since last release (if there are no major changes, do not bother yourself with releasing ;-). The ChangeLog is nearly machine-readable file of all changes in all of the files in the source tree. Use scripts like svn2cl to generate the skeleton and sed to change nicknames into realnames and such. Commit these to trunk.

Merge changes to stable tree. This will usually work just nicely since stable releases will not have changes that cause conflicts. If there are changes to API or backwards incompatible changes you should not be making stable release in the first place.

    <nowiki>
    $ svn co https://hfst.svn.sourceforge.net/svnroot/hfst/releases/stable-x.y \
    old-stable
    $ cd old-stable
    $ svn merge https://hfst.svn.sourceforge.net/svnroot/hfst/trunk/hfst???
    [double-check that everything merged nicely]
    [assuming it didn't, revert and do a step-by-step svn merge -c]
    $ svn commit
    
    </nowiki>

Copy the distribution tarball to sourceforge's file release system and tag the version trees:

    <nowiki>
    $ make dist
    $ scp hfst???.tar.gz \
    username,hfst@frs.sourceforge.net:/home/frs/project/h/hf/hfst/hfst/
    $ svn cp https://svn.hfst.sourceforge.net/svnroot/hfst/trunk/hfst??? \
    https://svn.hfst.sourceforge.net/svnroot/hfst/tags/release???
    
    </nowiki>

Release is done. Now you can play games with sourceforge's web-based admin tools to tweak the details.

## Library-specific practices

Libraries are used by internal and external projects altogether, so there are many requirements to them. API stability is one of them; public symbols may not be deleted or modified between releases, it is legal to add new ones though. The libraries are versioned by releases, following library versioning standards, not the release numbers; HFST3 has version vector 1.x.y. Libraries do not print unless asked, error handling is done by exceptions in C++ or return values in C.

## Tool-specific practices

All command line tools follow same argument processing logic, implemented in getopt_long. The non-interactive tools by default print only warnings and errors, but user may specify more verbose or quiet processing. Quiet processing mode must not print anything else than fatal errors. If stdout is not reserved for piped output, messages and warnings are printed to stdout, otherwise stderr. Stderr is always used for error messages.

The typical command line tool works like this:

<nowiki>
    hfst_set_program_name(char*, char*, char*)
    getopt loop (more or less standard, use inc/)
    verify option sanity (enough input files, files readable, writable)
    open inputs
    process inputs, write outputs
    clean up and die
    To write output to users:
    
    On errors, error(int,int,char*,...) should be used.
    ...when parsing a text based file, error_at_line(int,int,char*,unsigned,char*,...)
    Warnings may use warning_printf(char*, ...) or if (not quiet) fprintf(FILE*,char*,...)
    When verbose is on, each step should include informative verbose_printf(char*, ...) or if (verbose and not quiet)     fprintf(FILE*,char*,...).
    When debug is on, additionally each intermediate result may be saved with debug_save_transducer(HfstTransducer, char*). debug_printf(char*, ...) is also available.
    For other cases, use if (not silent and verbose) fprintf(message_out, ...),
    
    </nowiki>

## References 

Programming style in wikipedia - Permanent link to referred version

http://geosoft.no/development/cppstyle.html – C++ style guide
http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml – Google’s C++ style guide
OpenFST supposedly uses this, HFST may prefer the earlier guide where conflicting
http://www.gnu.org/prep/standards/standards.html – GNU’s style, programming practices and everything
Incl. C style guide, error message format, standard for command line swithces, documents to be included in distribution etc. etc.

These are software that should be used with all HFST projects that have public releases.

http://www.gnu.org/software/autoconf/manual/autoconf.html – GNU Autoconf (for all HFST software with build systems)
http://www.gnu.org/software/automake/manual/automake.html – GNU Automake (for all HFST software with build systems)
http://www.gnu.org/software/libtool/manual/libtool.htm &#8211: GNU Libtool (for all HFST software with loadable static/dynamic libraries)
http://www.gnu.org/software/gettext/manual/gettext.html &8211; GNU gettext (for all HFST software with NLS support)
http://freshmeat.net/projects/buildconf/ – autogen.sh (because autoreconf does not seem to work as intended)
http://www.valgrind.org/docs/manual/index.html – Valgrind (released software should not have memory leaks)
http://flex.sourceforge.net/manual/ – Flex manual
http://www.gnu.org/software/bison/manual/ – Bison manual
http://www.gnu.org/software/make/manual/ – GNU make manual
http://svnbook.red-bean.com/ – Subversion is the version control system used over in sourceforge
These are the resources that define compatibility in HFST tools. Also, the reference implentations are used to clone the other software behaviour as accurately as possible.

http://www.xrce.xerox.com/competencies/content-analysis/fssoft/docs/lexc-93/lexc93.html – Xerox lexc Xerox has apparently deleted these resources during 2009, if someone finds newer references, pleas contact
http://www.xrce.xerox.com/competencies/content-analysis/fssoft/docs/twolc-92/twolc92.html – Xerox twolc Xerox has apparently deleted these resources during 2009, if someone finds newer references, pleas contact
http://www.xrce.xerox.com/competencies/content-analysis/fssoft/docs/fst-97/xfst97.html – XFST Xerox has apparently deleted these resources during 2009, if someone finds newer references, pleas contact
http://www.xrce.xerox.com/competencies/content-analysis/fsCompiler/fssyntax.html – Xerox Regular Expressions syntax and semantics Xerox has apparently deleted these resources during 2009, if someone finds newer references, pleas contact
http://www.xrce.xerox.com/competencies/content-analysis/fsCompiler/fssyntax-explicit.html – More about Regular Expressions Xerox has apparently deleted these resources during 2009, if someone finds newer references, pleas contact
http://www.stanford.edu/~laurik/fsmbook/home.html – The Black Book
http://www.ims.uni-stuttgart.de/projekte/gramotron/SOFTWARE/SFST.html – SFST home
