# Command Line Tools Usage

HFST tools contain number of different command line utilities, and their parameters vary on case by case basis. If in doubt, parameter `--help` will always show the parameters of a tool. For further instructions and examples, see tool-specific wiki pages listed [[here|Command-Line-Tools]].

## Common parameters

Parameters common for all commandline programs.

<nowiki>
    
    -h, --help	Print help message
    -V, --version	Print version info
    -v, --verbose	Print verbosely while processing
    -q, --quiet	Do not print output
    -s, --silent	Alias of --quiet
    
</nowiki>

Parameters common for all commandline programs taking one input stream and writing transducers or text as output.

<nowiki>
    
    -i, --input=FILENAME	Read input from FILENAME
    -o, --output=FILENAME	Write output to FILENAME
    
</nowiki>

If output parameter is not given, the transducer or text output will be written to standard output stream. That is, following are equivalent in terms of output processing:

<nowiki>
    
    hfst-toolname --output=transducer.hfst
    hfst-toolname > transducer.hfst
    
    hfst-toolname --output=text.txt
    hfst-toolname > text.txt
    
</nowiki>

If the resulting transducer is written into the standard output stream, warnings and verbose output are printed to standard error stream instead of standard output. Error messages are always printed to standard error stream.
