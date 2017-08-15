# hfst-invert

## Purpose

Invert a transducer.

## Usage

The help message:

 <nowiki>
    
    Usage: hfst-invert [OPTIONS...] [INFILE]
    Invert a transducer
    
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

## Examples

 <nowiki>
    
    $ echo 'cat:dog' | hfst-strings2fst -f sfst | hfst-invert | hfst-fst2strings 
    dog:cat
    
</nowiki>
