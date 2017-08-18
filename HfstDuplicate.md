# hfst-duplicate

## Purpose

Use first transducer of an archive repeatedly.

## Usage

The help message:

 <nowiki>
    
    Usage: hfst-duplicate [OPTIONS...] [INFILE]
    Use first transducer of an archive repeatedly
    
    Common options:
      -h, --help             Print help message
      -V, --version          Print version info
      -v, --verbose          Print verbosely while processing
      -q, --quiet            Only print fatal erros and requested output
      -s, --silent           Alias of --quiet
    Input/Output options:
      -i, --input=INFILE     Read input transducer from INFILE
      -o, --output=OUTFILE   Write output transducer to OUTFILE
    Archive options:
      -n, --n-last=NUMBER   Duplicate each transducer NUMBER times
    
    If OUTFILE or INFILE is missing or -, standard streams will be used.
    Format of result depends on format of INFILE
    NUMBER must be a positive integer as parsed by strtoul base 10
    
    Report bugs to <hfst-bugs@helsinki.fi> or directly to our bug tracker at:
    <https://sourceforge.net/tracker/?atid=1061990&group_id=224521&func=browse>
    
</nowiki>

## Examples

...
