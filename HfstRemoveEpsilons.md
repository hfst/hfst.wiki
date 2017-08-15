# hfst-remove-epsilons

## Purpose

Remove epsilons from a transducer, i.e. create an equivalent transducer that has no epsilon transitions.

## Usage

The help message:

 <nowiki>
    
    Usage: hfst-remove-epsilons [OPTIONS...] [INFILE]
    Remove epsilons from a transducer
    
    Common options:
      -h, --help             Print help message
      -V, --version          Print version info
      -v, --verbose          Print verbosely while processing
      -q, --quiet            Only print fatal erros and requested output
      -s, --silent           Alias of --quiet
    Input/Output options:
      -i, --input=INFILE     Read input transducer from INFILE
      -o, --output=OUTFILE   Write output transducer to OUTFILE
    
    If OUTFILE or INFILE is missing or -, standard streams will be used.
    Format of result depends on format of INFILE
    
    Report bugs to <hfst-bugs@helsinki.fi> or directly to our bug tracker at:
    <https://sourceforge.net/tracker/?atid=1061990&group_id=224521&func=browse>
    
</nowiki>
