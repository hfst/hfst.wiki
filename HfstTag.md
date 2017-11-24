## hfst-tag

The tagger programs are part of HFST (University of Helsinki Finite State Transducer interface) finite state toolkit distribution; a tool that creates weighted transducer for suffix based guessing. This tool is licenced under GNU GPL version 3 (other licences may be available at request). The licence can be found from file COPYING. 

## Installation

Configure hfst using `--enable-tagger`.

## Usage

 <nowiki>

    Usage: (null) [OPTIONS...] [INFILE]
    Tag a text file given from stdin using an hfst tagger.
    
    Common options:
      -h, --help             Print help message
      -V, --version          Print version info
      -v, --verbose          Print verbosely while processing
      -q, --quiet            Only print fatal erros and requested output
      -s, --silent           Alias of --quiet
    Input/Output options:
      -i, --input=INFILE     Read input transducer from INFILE
      -o, --output=OUTFILE   Write output transducer to OUTFILE

</nowiki>

The tool is used to tag text from STDIN with a tagger, which has been compiled using the tool [[hfst-train-tagger|HfstTrainTagger]].

[[hfst-train-tagger|HfstTrainTagger]] produces two files from its training data file `some_tagger_name.lex` and `some_tagger_name.seq` (currently it also produces an auxiliary file `some_tagger_name`). Usage of hfst-tag is 

 <nowiki>

    hfst-tag -i some_tagger_name

</nowiki>

The input data should consist of words one word or (other token such as comma) per line. Sentences should be separated by empty lines. E.g.

 <nowiki>

    This
    is
    a
    sentence
    .
    
    This
    is
    another
    sentence
    .

</nowiki>

The program prints the tagged input to STDOUT. Words and tags are separated by tabs. E.g.

 <nowiki>

    ThisDT
    isVBZ
    aDT
    sentenceNN
    ..
    
    ThisDT
    isVBZ
    anotherDT
    sentenceNN
    ..

</nowiki>
 
## Help message

 <nowiki>

    Usage: hfst-tag [OPTIONS...] [INFILE]
    Tag a text file given from stdin using an hfst tagger.
    
    Common options:
      -h, --help             Print help message
      -V, --version          Print version info
      -v, --verbose          Print verbosely while processing
      -q, --quiet            Only print fatal erros and requested output
      -s, --silent           Alias of --quiet
    Input/Output options:
      -i, --input=INFILE     Read input transducer from INFILE
      -o, --output=OUTFILE   Write output transducer to OUTFILE
    
    
    Report bugs to <hfst-bugs@helsinki.fi> or directly to our bug tracker at:
    <https://sourceforge.net/tracker/?atid=1061990&group_id=224521&func=browse>
    
</nowiki>
