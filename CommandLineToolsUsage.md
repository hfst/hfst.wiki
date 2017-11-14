# Command Line Tools Usage

HFST tools contain number of different command line utilities, and their parameters vary on case by case basis. If in doubt, parameter `--help` will always show the parameters of a tool. For further instructions and examples, see tool-specific wiki pages listed [[here|Command-Line-Tools]].

## Common parameters

Parameters common for all commandline programs.

<nowiki>
    
    -h, --help	Print help message
    -V, --version	Print version info
    -v, --verbose	Print verbosely while processing
    -q, --quiet	Do not print output
    -s, --silent	Alias of --quiet
    
</nowiki>

Parameters common for all commandline programs taking one input stream and writing transducers or text as output.

<nowiki>
    
    -i, --input=FILENAME	Read input from FILENAME
    -o, --output=FILENAME	Write output to FILENAME
    
</nowiki>

If output parameter is not given, the transducer or text output will be written to standard output stream. That is, following are equivalent in terms of output processing:

<nowiki>
    
    hfst-toolname --output=transducer.hfst
    hfst-toolname > transducer.hfst
    
    hfst-toolname --output=text.txt
    hfst-toolname > text.txt
    
</nowiki>

If the resulting transducer is written into the standard output stream, warnings and verbose output are printed to standard error stream instead of standard output. Error messages are always printed to standard error stream.

## Input parameters for unary operator tools 

The input filename may also be specified as free argument of command line or given through standard input, that is, the following are equivalent in terms of input file processing:

<nowiki>
    
    hfst-toolname --input=transducer.hfst
    hfst-toolname transducer.hfst
    cat transducer.hfst | hfst-toolname
    
    hfst-toolname --input=text.txt
    hfst-toolname text.txt
    cat text.txt | hfst-toolname
    
</nowiki>

Unary operations are:

[[hfst-determinize|HfstDeterminize]], [[hfst-fst2strings|HfstFst2Strings]], [[hfst-fst2txt|HfstFst2Txt]], [[hfst-fst2fst|HfstFst2Fst]], [[hfst-head|HfstHead]], [[hfst-invert|HfstInvert]], [[hfst-minimize|HfstMinimize]], [[hfst-name|HfstName]], [[hfst-project|HfstProject]], [[hfst-push-weights|HfstPushWeights]], [[hfst-remove-epsilons|HfstRemoveEpsilons]], [[hfst-repeat|HfstRepeat]], [[hfst-reverse|HfstReverse]], [[hfst-split|HfstSplit]], [[hfst-strings2fst|HfstStrings2Fst]], [[hfst-summarize|HfstSummarize]], [[hfst-tail|HfstTail]], [[hfst-txt2fst|HfstTxt2Fst]]

## Parameters for binary operator tools 

<nowiki>
    
    -1, --input1=FILENAME	Read first input transducer from FILENAME
    -2, --input2=FILENAME	Read second input transducer from FILENAME
    
</nowiki>

It is also possible to give one or both of the filenames as free arguments on command line, that is, all following are equivalent in terms of processing:

<nowiki>
    
    hfst-toolname --input1=first.hfst --input2=second.hfst
    hfst-toolname first.hfst second.hfst
    hfst-toolname --input1=first.hfst second.hfst
    hfst-toolname --input2=second.hfst first.hfst
    cat first.hfst | hfst-toolname --input2=second.hfst
    cat first.hfst | hfst-toolname second.hfst
    cat second.hfst | hfst-toolname --input1=first.hfst
    
</nowiki>

If the binary operator is not commutative, the `input1` or first transducer is the first or leftmost operand. E.g. for composition `input1`’s output level is matched against `input2`’s input level.

Binary operations are:

[[hfst-compare|HfstCompare]], [[hfst-compose|HfstCompose]], [[hfst-concatenate|HfstConcatenate]], [[hfst-conjunct|HfstConjunct]], [[hfst-disjunct|HfstDisjunct]], [[hfst-subtract|HfstSubtract]]

[[hfst-compose-intersect|HfstComposeIntersect]] takes two transducer inputs as parameters in the same way as the rest of the binary tools, although it processes the inputs in a slightly different way.

## Parameters for tools operating on arbitrary number of transducers 

For tools that operate on arbitrary number of input transducers, the list of filenames must be given as free parameters of command line, e.g.:

<nowiki>
    
    hfst-toolname input1.hfst input2.hfst ... input-n.hfst
    
</nowiki>

HFST tools that operate on multiple input parameters are:

[[hfst-lexc|HfstLexc]]

## Defining the backend format 

The tools that create transducers from scratch ([[hfst-sfstpl2fst|HfstSfstPl2Fst]], [[hfst-regexp2fst|HfstRegexp2Fst]], [[hfst-strings2fst|HfstStrings2Fst]]) or AT&T format ([[hfst-txt2fst|HfstTxt2Fst]]) or perform binary format conversion ([[hfst-fst2fst|HfstFst2Fst]]) may specify the backend format of the resulting binary transducer(s).

<nowiki>
    
    -f, --format=FORMAT	Use backend FORMAT
    
</nowiki>

Legal parameters of `FORMAT` depend on backend library supports compiled in HFST. The default backend format, if available, is openfst-tropical. All available backend formats supported can be obtained with the command `hfst-format --list`. At time of HFST 3, the following strings are allowed:

| *allowed strings* | *used backend* | *note* |
| ----------------- | -------------- | ------ |
| sfst | SFST backend | |
| ofst-tropical, openfst-tropical, openfst, ofst | OpenFST standard automata with tropical semiring weights (default) | |
| ofst-log, openfst-log | OpenFST with log weights | |
| foma | foma backend | |
| optimized-lookup-weighted, olw, optimized-lookup, ol | HFST's lookup-optimized automata with weights | Not supported by hfst-regexp2fst or hfst-sfstpl2fst |
| optimized-lookup-unweighted, olu | HFST's lookup-optimized automata without weights | Not supported by hfst-regexp2fst or hfst-sfstpl2fst |

Tools that take transducer(s) as input use the backend functions of the input transducers and write output in the same format. To use the functions of a different transducer library, the user must perform explicit conversion with [[hfst-fst2fst|HfstFst2Fst]]. For example, if `transducer.sfst` is a binary transducer in SFST format and the user wishes to use foma's inversion function and get the result in SFST format, the following commands are needed:

<nowiki>
    
    cat transducer.sfst | hfst-fst2fst --format foma | hfst-invert | hfst-fst2fst --format sfst
    
</nowiki>

The optimized lookup backend format is not supported by most tools, as it is mainly intended for fast lookup. The tools that support it are [[hfst-lookup|HfstLookup]], [[hfst-fst2fst|HfstFst2Fst]], [[hfst-txt2fst|HfstTxt2Fst]], [[hfst-fst2txt|HfstFst2Txt]], [[hfst-strings2fst|HfstStrings2Fst]] and [[hfst-format|HfstFormat]].

## Parameters for tools that support weights given on the command line (TODO???)

The tools hfst-regexp2fst and hfst-strings2fst have the following option:

<nowiki>
    
    -w, --weight=NUMBER    Use NUMBER as default weight instead of semiring one
    
</nowiki>

The weight `NUMBER` is parsed using standard library's strtod(3) implementation. The semantics for weights depends on selected backend.

## Tool-specific parameters 

For more detailed info on the parameters of a tool, see their [[wiki pages|Command-Line-Tools]].

## Transducer and file formats 

The software is essentially created around the concept of synchronized transducers, i.e. the input and the output symbols of a transducer are synchronized symbol pairs. In order to reduce the number of different versions of our tools, one character encoding convention must be used for the input and output text formats. Currently Unicode with UTF8 is used in all utilities and all our demo lexicons are implemented in UTF8 (even the English lexicon).

In order to allow different input modes for various functionalities, it was found most convenient to separate the conversions between string, text and binary formats into separate modules. Unless otherwise specified on the command line, we assume that the input is read from the standard input and the output is directed to the standard output. The input and output may specify or contain several transducers. Transducers in text format are separated by a transducer delimiter ("--" plus a newline). A delimiter at the end of a file indicates that an empty transducer follows. A sequence of two delimiters indicates an empty transducer in between.

## Transducer formats 

HFST 3 stores automata in HFST automata container format, which consists of HFST3\0 magic sequence, HFST 3 metadata header, and the backend's own automaton in original format.

For operations that input and output transducers, the output is always of same type as input(s) and this cannot be overriden (except for [[hfst-fst2fst|HfstFst2Fst]]). The command line tools are file-format independent, they select the function based on the input data type. All input transducers are assumed to have the same binary format (which is concluded from the first transducer in the first transducer input). In the text-to-transducer tools, the format is selected by the user with options. To convert between different transducer binary formats, the tool [[hfst-fst2fst|HfstFst2Fst]] is provided. Tools which operate on multiple transducers, will issue error message if fed with different types of transducers.

## Transducer input and output 

The tools support transducer files (or pipelined transducer input/output) containing a sequence of transducers.

If tools that take a single transducer input are used, the tools repeat the operation for each input transducer in the input as if they had been provided in separate invocations.

The tools that take two transducer inputs repeat the operation pairwise for each pair of transducers read from the inputs. The transducer inputs must contain the same number of transducers, else the program exits and prints an error message. An exception is the case where the first input contains one or more transducers and the second one exactly one transducer. In this case the operation is applied for each transducer in the first input so that the second transducer remains the same all the time.

The tool [[hfst-compose-intersect|HfstComposeIntersect]] allows both transducer inputs contain one or more transducers and the inputs can have a different number of transducers. The tool applies composing intersection for each transducer in the first input so that the set of transducers (i.e. all transducers read from the second input) remains same all the time.

To further operate on sequences of transducers, tools [[hfst-head|HfstHead]], [[hfst-tail|HfstTail]] and [[hfst-split|HfstSplit]] can be used.

## Transition symbols 

For tools that take strings or AT&T text format as input or print them as output, the following special symbols are reserved:

| *symbol* | *meaning* |
| -------- | --------- |
| "@_EPSILON_SYMBOL_@" | The epsilon. |
| "@0@" | An alternative representation of the epsilon. |
| "@_UNKNOWN_SYMBOL_@" | Any symbol not known to a transducer. |
| "@_IDENTITY_SYMBOL_@" | Any identity symbol pair not known to a transducer. |

Some tools may take input or produce output that uses a different formalism. For instance, in SFST programming language the epsilon is always denoted as "<>". However, the resulting transducers always use the above-mentioned special symbols:

<nowiki>
    
    $ echo "<>:a" | hfst-sfstpl2fst -f sfst | hfst-fst2txt
    @0@  a    0    1
    1
    
</nowiki>

The internal representation of a transition label in a transducer is a number. The mapping from symbols (strings) to numbers is done internally. If the mappings differ between transducers, harmonization is carried out.

## Reporting bugs 

All bugs in command line tools shall be reported to Github [issue tracker](https://github.com/hfst/hfst/issues). It is good to include at least steps to reproduce the error (i.e. exact command(s) used), and first line of output of command `hfst-tool --version`. E.g. include the following in your message:

<nowiki>
    
    $ hfst-tool --version
    HFST Toolname 0.1 (hfst 3.0)
    $ hfst-toolname [PARAMETERS that fail]
    Failure output
    
</nowiki>

