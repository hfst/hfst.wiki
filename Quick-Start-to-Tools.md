# Tool User Quick Start

## Download and compile a lexicon

If you have [[installed hfst|Download-And-Install]], download a Finnish lexicon text file from:

http://hfst.github.io/downloads/finntreebank.lexc

and use the commands mentioned in the beginning of the file:

 <nowiki>

    hfst-lexc -v -f foma finntreebank.lexc -o finntreebank.inverted.hfst
    hfst-invert -v finntreebank.inverted.hfst -o finntreebank.debug.hfst
    hfst-fst2fst -v finntreebank.debug.hfst -f olw -o finntreebank.hfst

</nowiki>

You may also download some precompiled lexicons for various languages from

https://sourceforge.net/projects/hfst/files/resources/morphological-transducers/

## Use the lexicon

You can try out the Finnish lexicon with some word, e.g. "testi":

 <nowiki>

    echo "testi" | hfst-lookup finntreebank.hfst

</nowiki>

and you should get the line:

 <nowiki>

    testi testi<N><sg><nom> 0.000000

</nowiki>

Try a non-word

 <nowiki>

    echo "xtesti" | hfst-lookup finntreebank.hfst

</nowiki>

and you should get:

 <nowiki>

    xtesti xtesti+? inf

</nowiki>

## Other lookup tools

There is a tool that does some useful things with capital letters, but may be slightly slower. You can feed it text and not only single words:

 <nowiki>

    cat your-text | hfst-proc [--xerox] finntreebank.hfst

</nowiki>

On the other hand, if you need speed, e.g. when you have millions of words to analyze, you may wish to feed your list of words to the lookup command:

 <nowiki>

    cat your-list | hfst-lookup finntreebank.hfst

</nowiki>

All commands have various parameters that will give you different formatting of the output. You get advice on those with the --help option, e.g. `hfst-lookup --help`.
