TODO: READ THROUGH AND FIX TO MEDIAWIKI FORMAT

hfst-optimized-lookup-java 
Note 
hfst-optimized-lookup-java is not current. The transducers shipped with hfst 2.0 work, but since then there have been bugfixes and changes to the binary transducer format not reflected in hfst-optimized-lookup-python. For support, please email hfst-bugs@helsinki.fi

Purpose 
Load a transducer in the HFST optimized lookup format, take input one word at a time and output analyses.

Usage 
From the command line:

java HfstOptimizedLookup TRANSDUCER
Once the transducer is loaded, input is taken on stdin and output is given on stdout. Each input word should be separated by a newline. To input and output files, UNIX redirection is recommended, eg.

java HfstOptimizedLookup TRANSDUCER < INPUTFILE > OUTPUTFILE
If you use the jar package, run:

java -jar hfst-ol.jar TRANSDUCER
Download 
Optimized lookup for Java can be downloaded from our Sourceforge page.