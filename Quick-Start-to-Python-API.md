***THIS PAGE IS UNDER CONSTRUCTION***

# Python API User Quick Start

## Download and compile a lexicon

If you have [[installed hfst package|Download-And-Install]], download a Finnish lexicon text file from:

http://hfst.github.io/downloads/finntreebank.lexc

start python and execute:

 <nowiki>

    import hfst
    hfst.set_default_fst_type(hfst.ImplementationType.FOMA_TYPE)
    tr = hfst.compile_lexc_file('finntreebank.lexc')
    tr.invert()
    tr.convert(hfst.ImplementationType.HFST_OL_TYPE)

</nowiki>

You may also download some precompiled lexicons for various languages from

https://sourceforge.net/projects/hfst/files/resources/morphological-transducers/

## Use the lexicon

You can try out the Finnish lexicon with some words:

 <nowiki>

    import sys
    for line in sys.stdin:
        print(tr.lookup(line.replace('\n',''), output='text'))

</nowiki>

Try the word "testi" and you should get something like:

 <nowiki>

    testi<N><sg><nom> 0.000000

</nowiki>

Try a non-word "xtesti" and you get something like:

 <nowiki>

    0

</nowiki>

## More information

The `help` command of python is probably useful when finding information on the package, a class in it or a given function in a class:

 <nowiki>

    help(hfst)
    help(hfst.HfstTransducer)
    help(hfst.HfstTransducer.lookup)

</nowiki>

See also the Python API [documentation](https://hfst.github.io/python/index.html).


