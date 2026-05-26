# hfst-lexc

## Purpose

Compile lexc files into an HFST transducer.

## Usage

hfst-lexc [OPTIONS] [INFILEs...]

The help message:

 <nowiki>
    
    Usage: hfst-lexc [OPTIONS...] [INFILE1...]]
    Compile lexc files into transducer
    
    Common options:
      -h, --help             Print help message
      -V, --version          Print version info
      -v, --verbose          Print verbosely while processing
      -q, --quiet            Only print fatal erros and requested output
      -s, --silent           Alias of --quiet
    Input/Output options:
      -f, --format=FORMAT     compile into FORMAT transducer
      -o, --output=OUTFILE    write result into OUTFILE
    Lexc options:
      -A, --alignStrings      align characters in input and output strings
      -E, --encode-weights    encode weights when minimizing (default is false)
      -F, --withFlags         use flags to hyperminimize result
      -M, --minimizeFlags     if --withFlags is used, minimize the number of flags
      -R, --renameFlags       if --withFlags and --minimizeFlags are used, rename
                              flags (for testing)
      -x, --xerox-composition=VALUE Whether flag diacritics are treated as ordinary
                                    symbols in composition (default is true).
      -X, --xfst=VARIABLE     toggle xfst compatibility option VARIABLE.
      -Werror                 treat warnings as errors
      -Wall                   turn on all warnings
    
    If INFILE or OUTFILE are omitted or -, standard streams will be used
    The possible values for FORMAT are { sfst, openfst-tropical, openfst-log,
    foma, optimized-lookup-unweighted, optimized-lookup-weighted }.
    VALUEs recognized are {true,ON,yes} and {false,OFF,no}.
    Xfst variables are {flag-is-epsilon (default OFF)}.
    
    Examples:
      hfst-lexc -o cat.hfst cat.lexc               Compile single-file lexicon
      hfst-lexc -o L.hfst Root.lexc 2.lexc 3.lexc  Compile multi-file lexicon
    
    Using weights:
      LEXICON Root
      cat # "weight: 2" ;    Define weight for a word
      <[dog::1]+> # ;        Use weights in regular expressions
    
    Using weights has an effect only if FORMAT is weighted, i.e.
    { openfst-tropical, openfst-log, optimized-lookup-weighted }.
    
    Report bugs to <hfst-bugs@helsinki.fi> or directly to our bug tracker at:
    <https://sourceforge.net/tracker/?atid=1061990&group_id=224521&func=browse>
    
</nowiki>


## Details

If you want to automate FST building in your Makefiles, the following suffix rule (or similar) may be useful:

 <nowiki>

    %.lexc.hfst: %.hlexc
        $(HFSTLEXC) --verbose --output=$@ $<
    
    # of course for any sufficiently reasonable morphology there are dozens of files:
    unk.lexc.hfst: unk.root.hlexc unk.verbs.hlexc unk.nouns.hlexc unk.others.hlexc
        $(HFSTLEXC) -v -o $@ $^

</nowiki>

### Error messages and warnings

Many of the messages are modelled after xerox's `lexc` utility.

Do note that, if you do not specify --verbose nor --quiet, warnings and
errors will still be printed, but little else. If absolutely no output needs to
be printed, --quiet may be used to suppress non-fatal warnings.

The error messages can be fine-tuned in the same way as with `gcc`, e.g. `-Wall` turns on all warning messages and `-Werror` makes all warnings critical. Non-critical warnings are all named and can be switched on or off separately, e.g. `-Wmissing-alphabets` will warn about all undeclared alphabets and `-Wall -Wno-missing-alphabets` will turn on all warnings except the ones about missing alphabets. For most users `-Wall -Werror` is recommended as it will generally result in cleaner codebase.

### Examples

`hfst-lexc -o file.hfst file.hlexc`: compiles single lexicon with default options

`hfst-lexc -v -o file.hwfst file1.hlexc file2.hlexc`: compile weighted lexicons from multiple sources

### Weights

The following example recognizes the words "cat", "dog", "cats" and "dogs" with respective weights 2, 3, 5 and 6.

 <nowiki>
    Multichar_Symbols +Sg +Pl
    
    LEXICON Root
    cat     Num   "weight: 1"       ;
    dog     Num   "weight: 2"       ;
    
    LEXICON Num
    +Sg:    #     "weight: 1"       ;
    +Pl:s   #     "weight: 4"       ;

</nowiki>

The following example recognizes any number of consecutive cats with a weight equal to the number of cats, i.e. "cat" with weight 1, "catcat" with weight 2, etc.

 <nowiki>

    LEXICON Root
    <[cat::1]+>        #        ;

</nowiki>

Using weights has an effect only if `FORMAT` is weighted, i.e. `{ openfst-tropical, openfst-log, optimized-lookup-weighted }`.
For more information on using weights in regular expressions, see [[here|Weights]].

#### Shortcomings and caveats with weights

For more information, see [[here|Weights#shortcomings-and-caveats]].
Notice especially that [[minimization is not possible|Weights#determinization-and-minimization]] for all weighted automata. E.g. the following simple example requires the option `--encode-weights` or the minimization algorithm will run until all memory is used:

 <nowiki>

    LEXICON Root
    <[a::1]+>        #        ;
    <[a::2]+>        #        ;
    
</nowiki>

### Known bugs

   * Using &lt; &#64;&quot;filename&quot; &gt; construction to read automata of other format than -f switches value may not work
   * Last row of lexicon must also be ended with a semicolon ;.
   * The original lexc user interface is not included, you must do everything with command line
   * % cannot be used to break multicharacter symbols apart; both ij and i%j will be parsed as character ij, if such exists. Work around by inserting 0, not %, between symbols.
   * Encodings other than UTF-8 are not supported, by design. Use recode or iconv to convert legacy data.
   * If xerox style regular expressions are used, the compilation is significantly slower than only with string entries.
   * The flex based lexer uses lookahead, which could easily be replaced with yyless stuff.

