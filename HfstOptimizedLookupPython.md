TODO: is this up-to-date?

# hfst-optimized-lookup-python 

hfst-optimized-lookup-python provides a native Python package for lookup (both as a utility and as an interface) and a C++ implementation of the same, usable from Python via SWIG. The C++ version is much faster, and is recommended for practical use.

## Installation 

You can either install the package or just run it in the directory it comes in. To install, use the standard setup.py. See

<nowiki>
    
    python setup.py --help
    
</nowiki>

You probably just want (as root)

<nowiki>
    
    python setup.py install
    
</nowiki>

You'll need Python's setuptools to be installed for this to work.
hfst_lookup/hfst_lookup.py
provides the utility, which you can run locally, or import
hfst_lookup
as long as the package path is visible.
To install the SWIG-bound C++ code, you'll need a C++ compiler and SWIG.

<nowiki>
    
    cd swig
    swig -c++ -python hfst_lookup.i
    python setup.py build_ext --inplace
    
</nowiki>

should build the module in the local directory. You can run it there, or again install it with
python setup.py install

## Usage 

To run the lookup utility, run

hfst_lookup.py [name of transducer]

If you load hfst_lookup as a module, you can use the class OlTransducer from it to load and run transducers, like so:

<nowiki>
    
    my_transducer = Transducer(filename)
    for result in my_transducer.analyse(string_to_analyse):
        print result
    
</nowiki>

The results are (string, weight) pairs (Unicode strings and floating point numbers).
