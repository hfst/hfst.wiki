# hfst-affix-guessify

## Purpose

Create weighted affix guesser from automaton.

## Usage

The help message:

 <nowiki>

    Usage: hfst-affix-guessify [OPTIONS...] [INFILE]
    Create weighted affix guesser from automaton
    
    Common options:
      -h, --help             Print help message
      -V, --version          Print version info
      -v, --verbose          Print verbosely while processing
      -q, --quiet            Only print fatal erros and requested output
      -s, --silent           Alias of --quiet
    Input/Output options:
      -i, --input=INFILE     Read input transducer from INFILE
      -o, --output=OUTFILE   Write output transducer to OUTFILE
    Guesser parameters:
      -D, --direction=DIR   set direction of guessing
      -w, --weight=WEIGHT   set weight difference of affix lengths
    
    
    If OUTFILE or INFILE is missing or -, standard streams will be used.
    Format of result depends on format of INFILE
    DIR is either suffix or prefix, or suffix if omitted.
    WEIGHT is a weight of each arc not in the known suffix or prefix being guessed, as parsed with strtod(3), or 1.0 if omitted.
    
    Report bugs to <hfst-bugs@helsinki.fi> or directly to our bug tracker at:
    <https://sourceforge.net/tracker/?atid=1061990&group_id=224521&func=browse>

</nowiki>
