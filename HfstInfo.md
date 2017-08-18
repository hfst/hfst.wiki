# hfst-info

## Purpose

Print known data of the HFST library installed on the computer.

## Usage

The help message:

 <nowiki>

    Usage: hfst-info [OPTIONS...] [INFILE]
    show or test HFST versions and features
    
    Common options:
      -h, --help             Print help message
      -V, --version          Print version info
      -v, --verbose          Print verbosely while processing
      -q, --quiet            Only print fatal erros and requested output
      -s, --silent           Alias of --quiet
    Test features:
      -a, --atleast-version=MVER   require at least MVER version of HFST
      -e, --exact-version=EVER     require exactly EVER version of HFST
      -m, --max-version=UVER       require at most UVER version of HFST
      -f, --requirefeature=FEAT    require named FEAT support from HFST
    
    MVER, EVER or UVER version vectors must be composed of one to three full stop separated runs of digits.
    FEAT should be name of feature supported by HFST, such as SFST, foma or openfst
    
    Report bugs to <hfst-bugs@helsinki.fi> or directly to our bug tracker at:
    <https://sourceforge.net/tracker/?atid=1061990&group_id=224521&func=browse>
    
</nowiki>
