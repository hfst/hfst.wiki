# Package hfst

...

## List of contents of package hfst

| Item | Description |
| ------------- | ----------- |
| class AttReader | A class for reading input in AT&T text format and converting it into transducer(s). |
| class PrologReader | A class for reading input in prolog text format and converting it into transducer(s). |
| class HfstBasicTransducer | A simple transducer class with tropical weights. |
| class HfstBasicTransition | A transition class that consists of a target state, input and output symbols and a a tropical weight. |
| class HfstTransducer | A synchronous finite-state transducer. |
| class HfstInputStream | A stream for reading HFST binary transducers. |
| class HfstOutputStream | A stream for writing HFST binary transducers. |
| class MultiCharSymbolTrie | ???
| class HfstTokenizer | A tokenizer for creating transducers from UTF-8 strings. |
| class LexcCompiler | A compiler holding information contained in lexc style lexicons. |
| class XreCompiler | A regular expression compiler. |
| class PmatchContainer | A class for performing pattern matching. |
| class ImplementationType | Back-end implementations. |
| set_default_fst_type(impl) | Set default transducer implementation type. |
| get_default_fst_type() | Get default transducer implementation type. |
| fst_type_to_string(type) | Get a string representation of transducer implementation type \a type. |
| EPSILON='@_EPSILON_SYMBOL_@' | The string for epsilon symbol. |
| UNKNOWN='@_UNKNOWN_SYMBOL_@' | The string for unknown symbol. |
| IDENTITY='@_IDENTITY_SYMBOL_@' | The string for identity symbol. |
| fst(arg) | Get a transducer that recognizes one or more paths. |
| fst_to_fsa(fst, separator='') | Get a transducer (automaton) where each transition symbol pair isymbol:osymbol of \a fst is replaced with a transition isymbolosymbol:isymbolosymbol, adding \a separat\
or between isymbol and osymbol. |
| fsa_to_fst(fsa, separator='') | Get a transducer where each transition isymbolSosymbol:isymbolSosymbol of \a fsa is replaced a transition isymbol:osymbol, if \a separator is S. |
| tokenized_fst(arg, weight=0) | Get a transducer that recognizes the concatenation of symbols or symbol pairs in \a arg. |
| empty_fst() | Get an empty transducer. |
| epsilon_fst(weight=0) | Get an epsilon transducer. |
| regex(regexp, **kwargs) | Get a transducer as defined by regular expression \a regexp. |
| compile_sfst_file(filename, **kwargs) | Compile sfst file \a filename into a transducer. |
| compile_lexc_file(filename, **kwargs) | Compile lexc file \a filename into a transducer. |
| compile_xfst_file(filename, **kwargs) | Compile (is 'run' a better term?) xfst file \a filename.
| compile_pmatch_file(filename) | Compile pmatch expressions as defined in \a filename and return a tuple of transducers. |
| compile_twolc_file(inputfilename, outputfilename, **kwargs) | Compile twolc file \a inputfilename and store the result to file \a outputfilename. |
| compile_pmatch_expression(expr) | Compile a pmatch expression into a tuple of transducers. |
| start_xfst(**kwargs) | Start interactive xfst compiler. |
| read_att_input() | Read AT&T input from the user and return a transducer. |
| read_att_string(att) | Read a multiline string \a att and return a transducer. |
| read_att_transducer(f, epsilonstr=hfst.EPSILON) | Read next transducer from AT&T file pointed by \a f. \a epsilonstr defines the symbol used for epsilon in the file. |


### set_default_fst_type(impl)

Set default transducer implementation type.

Set the implementation type (SFST_TYPE, TROPICAL_OPENFST_TYPE, FOMA_TYPE) that is
used by default by all operations that create transducers. The default value is
TROPICAL_OPENFST_TYPE

@param impl An hfst.ImplementationType.


### get_default_fst_type()

Get default transducer implementation type.

If the default type is not set, it defaults to hfst.ImplementationType.TROPICAL_OPENFST_TYPE


### fst_type_to_string(type)

Get a string representation of transducer implementation type \a type.

@param type An hfst.ImplementationType.


### `EPSILON='@_EPSILON_SYMBOL_@'`

The string for epsilon symbol.

An example:

 <nowiki>
    
    fsm = hfst.HfstBasicTransducer()
    fsm.add_state(1)
    fsm.set_final_weight(1, 2.0)
    fsm.add_transition(0, 1, "foo", hfst.EPSILON)
    if not hfst.HfstTransducer(fsm).compare(hfst.regex('foo:0::2.0')):
        raise RuntimeError('')
    
</nowiki>

@note In regular expressions, "0" is used for the epsilon.
@see <a href="Symbols.html">Symbols</a>


### `UNKNOWN='@_UNKNOWN_SYMBOL_@'`

The string for unknown symbol.

An example:

 <nowiki>
    
    fsm = hfst.HfstBasicTransducer()
    fsm.add_state(1)
    fsm.set_final_weight(1, -0.5)
    fsm.add_transition(0, 1, "foo", hfst.UNKNOWN)
    fsm.add_transition(0, 1, "foo", "foo")
    if not hfst.HfstTransducer(fsm).compare(hfst.regex('foo:?::-0.5')):
        raise RuntimeError('')
    
</nowiki>

@note In regular expressions, "?" on either or both sides of a transition is used for the unknown symbol.
@see <a href="Symbols.html">Symbols</a>

---

## `IDENTITY='@_IDENTITY_SYMBOL_@'`

The string for identity symbol.

An example:

 <nowiki>
    
    fsm = hfst.HfstBasicTransducer()
    fsm.add_state(1)
    fsm.set_final_weight(1, 1.5)
    fsm.add_transition(0, 1, hfst.IDENTITY, hfst.IDENTITY)
    if not hfst.HfstTransducer(fsm).compare(hfst.regex('?::1.5')):
        raise RuntimeError('')
    
</nowiki>

@note In regular expressions, a single "?" is used for the identity symbol.
@see <a href="Symbols.html">Symbols</a>


### fst(arg)

Get a transducer that recognizes one or more paths.

@param arg See example below

Possible inputs:

 <nowiki>
    
    One unweighted identity path:
    'foo'  ->  [f o o]
    Weighted path: a tuple of string and number, e.g.
    ('foo',1.4)
    ('bar',-3)
    ('baz',0)
    Several paths: a list or a tuple of paths and/or weighted paths, e.g.
    ['foo', 'bar']
    ('foo', ('bar',5.0))
    ('foo', ('bar',5.0), 'baz', 'Foo', ('Bar',2.4))
    [('foo',-1), ('bar',0), ('baz',3.5)]
    A dictionary mapping strings to any of the above cases:
    {'foo':'foo', 'bar':('foo',1.4), 'baz':(('foo',-1),'BAZ')}
    
</nowiki>


### fst_to_fsa(fst, separator='')

Get a transducer (automaton) where each transition symbol pair isymbol:osymbol of \a fst is replaced with a transition isymbolosymbol:isymbolosymbol, adding \a separator between isymbol and osymbol.

@param fst The transducer.
@param separator The separator symbol inserted between input and output symbols.

Examples
 <nowiki>
    
    import hfst
    foo2bar = hfst.fst({'foo':'bar'})
    
</nowiki>
creates a transducer [f:b o:a o:r]. Calling
 <nowiki>
    
    foobar = hfst.fst_to_fsa(foo2bar)
    
</nowiki>
will create the transducer [fb:fb oa:oa or:or] and
 <nowiki>
    
    foobar = hfst.fst_to_fsa(foo2bar, '^')
    
</nowiki>
the transducer [f^b:f^b o^a:o^a o^r:o^r].

@see hfst.fsa_to_fst


### fsa_to_fst(fsa, separator='')

Get a transducer where each transition isymbolSosymbol:isymbolSosymbol of \a fsa is replaced a transition isymbol:osymbol, if \a separator is S.

@param fsa The transducer. Must be an automaton, i.e. for each transition, the input and output symbols must be the same. Else, a TransducerIsNotAutomatonException is thrown.
@param separator The symbol separating input and output symbol parts in \a fsa. If it is the empty string, length of each symbol in \a fsa (excluding special symbols of form "@...@") must be exactly 2. Else, a RuntimeError is thrown.

Examples:
 <nowiki>
    
    import hfst
    foo2bar = hfst.fst({'foo':'bar'})  # creates transducer [f:b o:a o:r]
    foobar = hfst.fst_to_fsa(foo2bar, '^')
    
</nowiki>
creates the transducer [f^b:f^b o^a:o^a o^r:o^r]. Then calling
 <nowiki>
    
    foo2bar = hfst.fsa_to_fst(foobar, '^')
    
</nowiki>
will create again the original transducer [f:b o:a o:r].
@see hfst.fst_to_fsa


### tokenized_fst(arg, weight=0)

Get a transducer that recognizes the concatenation of symbols or symbol pairs in \a arg.

@param arg The symbols or symbol pairs that form the path to be recognized.

Example
 <nowiki>
    
    import hfst
    tok = hfst.HfstTokenizer()
    tok.add_multichar_symbol('foo')
    tok.add_multichar_symbol('bar')
    tr = hfst.tokenized_fst(tok.tokenize('foobar', 'foobaz'))
    
</nowiki>
will create the transducer [foo:foo bar:b 0:a 0:z]


### empty_fst()

Get an empty transducer.

Empty transducer has one state that is not final, i.e. it does not recognize any string.

### epsilon_fst(weight=0)

Get an epsilon transducer.

Epsilon transducer has one state that is final (with final weight \a weight), i.e. it recognizes the empty string.

@param weight The weight of the final state.


### regex(regexp, **kwargs)

Get a transducer as defined by regular expression \a regexp.

@param regexp The regular expression defined with <a href="http://www.fsmbook.com/">Xerox transducer notation</a>.
@param kwargs Arguments recognized are: error.
@param error Where warnings and errors are printed. Possible values are sys.stdout, sys.stderr (the default), a StringIO or None, indicating a quiet mode.

Regular expression operators:

 <nowiki>
    
    
    ~   complement
    \   term complement
    &   intersection
    -   minus
    
    $.  contains once
    $?  contains optionally
    $   contains once or more
    ( ) optionality
    
    +   Kleene plus
    *   Kleene star
    
    ./. ignore internally (not yet implemented)
    /   ignoring
    
    |   union
    
    <>  shuffle
    <   before
    >   after
    
    .o.   composition
    .O.   lenient composition
    .m>.  merge right
    .<m.  merge left
    .x.   cross product
    .P.   input priority union
    .p.   output priority union
    .-u.  input minus
    .-l.  output minus
    `[ ]  substitute
    
    ^n,k  catenate from n to k times, inclusive
    ^>n   catenate more than n times
    ^>n   catenate less than n times
    ^n    catenate n times
    
    .r   reverse
    .i   invert
    .u   input side
    .l   output side
    
    \\\  left quotient
    
    Two-level rules:
    
     \<=   left restriction
     <=>   left and right arrow
     <=    left arrow
     =>    right arrow
    
    Replace rules:
    
     ->    replace right
     (->)  optionally replace right
     <-    replace left
     (<-)  optionally replace left
     <->   replace left and right
     (<->) optionally replace left and right
     @->   left-to-right longest match
     @>    left-to-right shortest match
     ->@   right-to-left longest match
     >@    right-to-left shortest match
    
    Rule contexts, markers and separators:
    
     ||   match contexts on input sides
     //   match left context on output side and right context on input side
     \\   match left context on input side and right context on output side
     \/   match contexts on output sides
     _    center marker
     ...  markup marker
     ,,   rule separator in parallel rules
     ,    context separator
     [. .]  match epsilons only once
    
    Read from file:
    
     @bin" "  read binary transducer
     @txt" "  read transducer in att text format
     @stxt" " read spaced text
     @pl" "   read transducer in prolog text format
     @re" "   read regular expression
    
    Symbols:
    
     .#.  word boundary symbol in replacements, restrictions
     0    the epsilon
     ?    any token
     %    escape character
     { }  concatenate symbols
     " "  quote symbol
    
    :    pair separator
    ::   weight
    
    ;   end of expression
    !   starts a comment until end of line
    #   starts a comment until end of line
    
</nowiki>


### compile_sfst_file(filename, **kwargs)

Compile sfst file \a filename into a transducer.

@param filename The name of the sfst file.
@param kwargs Arguments recognized are: verbose, output.
@param verbose Whether sfst file is processed in verbose mode, defaults to False.
@param output TODO: Where output is printed. Possible values are sys.stdout, sys.stderr, a StringI0, sys.stderr being the default.
@return On success the resulting transducer, else None.

### compile_lexc_file(filename, **kwargs)

Compile lexc file \a filename into a transducer.

@param filename The name of the lexc file.
@param kwargs Arguments recognized are: verbosity, with_flags, output.
@param verbosity The verbosity of the compiler, defaults to 0 (silent). Possible values are: 0, 1, 2.
@param with_flags Whether lexc flags are used when compiling, defaults to False.
@param output Where output is printed. Possible values are sys.stdout, sys.stderr, a StringIO, sys.stderr being the default?
@return On success the resulting transducer, else None.


### compile_xfst_file(filename, **kwargs)

Compile (is 'run' a better term?) xfst file \a filename.

@param filename The name of the xfst file.
@param kwargs Arguments recognized are: verbosity, quit_on_fail, output, type.
@param verbosity The verbosity of the compiler, defaults to 0 (silent). Possible values are: 0, 1, 2.
@param quit_on_fail Whether the script is exited on any error, defaults to True.
@param output Where output is printed. Possible values are sys.stdout, sys.stderr, a StringIO, sys.stderr being the default?
@param type Implementation type of the compiler, defaults to hfst.get_default_fst_type().
@return On success 0, else an integer greater than 0.


### compile_pmatch_file(filename)

Compile pmatch expressions as defined in \a filename and return a tuple of transducers.

An example:

If we have a file named streets.txt that contains:

 <nowiki>
    
    define CapWord UppercaseAlpha Alpha* ;
    define StreetWordFr [{avenue} | {boulevard} | {rue}] ;
    define DeFr [ [{de} | {du} | {des} | {de la}] Whitespace ] | [{d'} | {l'}] ;
    define StreetFr StreetWordFr (Whitespace DeFr) CapWord+ ;
    regex StreetFr EndTag(FrenchStreetName) ;
    
</nowiki>

we can run:

 <nowiki>
    
    defs = hfst.compile_pmatch_file('streets.txt')
    const = hfst.PmatchContainer(defs)
    assert cont.match("Je marche seul dans l'avenue des Ternes.") == "Je marche seul dans l'<FrenchStreetName>avenue des Ternes</FrenchStreetName>."
    
</nowiki>


### compile_twolc_file(inputfilename, outputfilename, **kwargs)

Compile twolc file \a inputfilename and store the result to file \a outputfilename.

@param inputfilename The name of the twolc input file.
@param outputfilename The name of the transducer output file.
@param kvargs Arguments recognized are: silent, verbose, resolve_right_conflicts, resolve_left_conflicts, type.
@param silent Whether compilation is performed in silent mode, defaults to False.
@param verbose Whether compilation is performed in verbose mode, defaults to False.
@param resolve_right_conflicts Whether right arrow conflicts are resolved, defaults to True.
@param resolve_left_conflicts Whether left arrow conflicts are resolved, defaults to False.
@param type` Implementation type of the compiler, defaults to hfst.get_default_fst_type().
@return On success zero, else an integer other than zero.



### compile_pmatch_expression(expr)

Compile a pmatch expression into a tuple of transducers.

@param expr A string defining how pmatch is done.
@see hfst.compile_pmatch_file


### start_xfst(**kwargs)

Start interactive xfst compiler.

@param kwargs Arguments recognized are: type, quit_on_fail.
@param quit_on_fail Whether the compiler exits on any error, defaults to False.
@param type Implementation type of the compiler, defaults to hfst.get_default_fst_type().


### read_att_input()

Read AT&T input from the user and return a transducer.

@return An HfstTransducer whose type is hfst.get_default_fst_type().

Read one AT&T line at a time from standard input and finally return an equivalent transducer.
An empty line signals the end of input.


### read_att_string(att)

Read a multiline string \a att and return a transducer.

@param att A string in AT&& format that defines the transducer.
@return An HfstTransducer whose type is hfst.get_default_fst_type().

Read \a att and create a transducer as defined in it.


### read_att_transducer(f, epsilonstr=hfst.EPSILON)

Read next transducer from AT&T file pointed by \a f. \a epsilonstr defines the symbol used for epsilon in the file.

@param f A python file
@param epsilonstr How epsilon is represented in the file. By default, "@_EPSILON_SYMBOL_@" and "@0@" are both recognized.

If the file contains several transducers, they must be separated by "--" lines.
In AT&T format, the transition lines are of the form:

 <nowiki>
    
    [0-9]+[\w]+[0-9]+[\w]+[^\w]+[\w]+[^\w]([\w]+(-)[0-9]+(\.[0-9]+))
    
</nowiki>

and final state lines:

 <nowiki>
    
    [0-9]+[\w]+([\w]+(-)[0-9]+(\.[0-9]+))
    
</nowiki>

If several transducers are listed in the same file, they are separated by lines of
two consecutive hyphens "--". If the weight
 <nowiki>
    
    ([\w]+(-)[0-9]+(\.[0-9]+))
    
</nowiki>
is missing, the transition or final state is given a zero weight.

NOTE: If transition symbols contains spaces, they must be escaped
as '\@_SPACE_\@' because spaces are used as field separators.
Both '\@0\@' and '\@_EPSILON_SYMBOL_\@' are always interpreted as
epsilons.


An example:
 <nowiki>
    
    0      1      foo      bar      0.3
    1      0.5
    --
    0      0.0
    --
    --
    0      0.0
    0      0      a        <eps>    0.2
    
</nowiki>

The example lists four transducers in AT&T format:
one transducer accepting the string pair &lt;'foo','bar'&gt;, one
epsilon transducer, one empty transducer and one transducer
that accepts any number of 'a's and produces an empty string
in all cases. The transducers can be read with the following commands (from a file named
'testfile.att'):
 <nowiki>
    
    transducers = []
    ifile = open('testfile.att', 'r')
    try:
        while (True):
            t = hfst.read_att_transducer(ifile, '<eps>')
            transducers.append(t)
            print("read one transducer")
    except hfst.exceptions.NotValidAttFormatException as e:
        print("Error reading transducer: not valid AT&T format.")
    except hfst.exceptions.EndOfStreamException as e:
    
    ifile.close()
    print("Read %i transducers in total" % len(transducers))
        
</nowiki>

Epsilon will be represented as hfst.EPSILON in the resulting transducer.
The argument \a epsilon_symbol only denotes how epsilons are represented
in \a ifile.

@bug Empty transducers are in theory represented as empty strings in AT&T format.
      However, this sometimes results in them getting interpreted as end-of-file.
      To avoid this, use an empty line instead, i.e. a single newline character.

@throws NotValidAttFormatException
@throws StreamNotReadableException
@throws StreamIsClosedException
@throws EndOfStreamException
@see #write_att
