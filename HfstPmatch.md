# hfst-pmatch

## Purpose

Perform matching/transformation on text streams with a RTN system.

## Usage

The help message:

 <nowiki>

    Usage: hfst-pmatch [OPTIONS...] TRANSDUCER
    perform matching/lookup on text streams
    
    Common options:
      -h, --help             Print help message
      -V, --version          Print version info
      -v, --verbose          Print verbosely while processing
      -q, --quiet            Only print fatal erros and requested output
      -s, --silent           Alias of --quiet
      -n  --newline          Newline as input separator (default is blank line)
      -x  --extract-tags     Only print tagged parts in output
      -l  --locate           Only print locations of matches
      -p  --profile          Produce profiling data
    Use standard streams for input and output.
    
    Report bugs to <hfst-bugs@helsinki.fi> or directly to our bug tracker at:
    <https://sourceforge.net/tracker/?atid=1061990&group_id=224521&func=browse>
    
</nowiki>

## Example

Given an inputfile streets.txt to  <nowiki>hfst-pmatch2fst</nowiki> like:

 <nowiki>

    define CapWord UppercaseAlpha Alpha* ;
    define StreetWordFr [{avenue} | {boulevard} | {rue}] ;
    define DeFr [ [{de} | {du} | {des} | {de la}] Whitespace ] | [{d&#39;} | {l&#39;}] ;
    define StreetFr StreetWordFr (Whitespace DeFr) CapWord+ ;
    regex StreetFr EndTag(FrenchStreetName) ;
    
</nowiki>

An interactive session with  <nowiki>hfst-pmatch</nowiki> might look like:

 <nowiki>

    hfst-pmatch streets.pmatch
    
    > Je marche seul dans l&#39;avenue des Ternes
    Je marche seul dans l&#39;<FrenchStreetName>avenue des Ternes </FrenchStreetName>
    
</nowiki>

A pipeline version of the same looks as follows:

 <nowiki>

    hfst-pmatch2fst < streets.txt > streets.hfst
    
    echo 'Je marche seul dans l&#39;avenue des Ternes' | hfst-pmatch -v streets.hfst 
    
    Je marche seul dans l&#39;<FrenchStreetName>avenue des Ternes</FrenchStreetName>

</nowiki>

## See also

[[hfst-pmatch2fst|HfstPmatch2Fst]]

