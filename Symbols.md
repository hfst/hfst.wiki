# Symbols in HFST

A transducer maps strings into strings. Strings are tokenized (i.e. divided) into symbols. Each transition
in a transducer has an input and output symbol. If the input symbol of a transition
matches a symbol of an input string, it is consumed and an output symbol equal to the output symbol
of the transition is produced.

There are some special symbols: the epsilon, unknown and identity.
Epsilon on input side consumes no symbol, epsilon on output side produces no symbol.
The unknown on input side matches any symbol, the unknown on output side produces any symbol.
If unknown is on both sides of a transition, it matches any symbol and produces any symbol other than the one that was matched on the input side.
The identity matches any symbol and produces the same symbol. It must always occur on both sides of a transition.
There is also a class of special symbols, called flag diacritics. They are of form

 <nowiki>
    
    @[PNDRCU][.][A-Z]+([.][A-Z]+)?@
    
</nowiki>

The internal string representation for epsilon is `@_EPSILON_SYMBOL_@`,
for unknown `@_UNKNOWN_SYMBOL_@` and for identity `@_IDENTITY_SYMBOL_@`.
These strings are used when referring to those symbols in individual transitions, e.g.

 <nowiki>
    
    fsm = hfst::implementations::HfstBasicTransducer();
    fsm.add_state(1);
    fsm.add_state(2);
    fsm.set_final_weight(2, 0.5);
    fsm.add_transition(0, 1, "@_EPSILON_SYMBOL_@", "@_UNKNOWN_SYMBOL_@");
    fsm.add_transition(1, 2, "@_IDENTITY_SYMBOL_@", "@_IDENTITY_SYMBOL_@");
    
</nowiki>

or reading and printing transitions in AT&T (or prolog) format (hfst-txt2fst, hfst-fst2txt):

 <nowiki>
    
    0 1 @_EPSILON_SYMBOL@ @_UNKNOWN_SYMBOL_@ 0.0
    1 2 @_IDENTITY_SYMBOL@ @_IDENTITY_SYMBOL_@ 0.0
    2 0.5
    
</nowiki>

There is also a shorter string for epsilon in AT&T format, `@0@`.

In hfst-regexp2fst, hfst-xfst, hfst-lexc regexps:

The syntax of regular expressions follows the Xerox formalism,
where the following symbols are used instead: `0` for epsilon, and `?` for unknown and identity.
On either side of a transition, `?` means the unknown. As a single symbol, `?` means identity-to-identity transition.
On both sides of a transition `?` means the combination of unknown-to-unknown AND identity-to-identity transitions.
If unknown-to-unknown transition is needed, it can be given as the subtraction `[?:? - ?]`. Some examples:

 <nowiki>
    
    '0:foo'   # epsilon to "foo"
    '0:foo'   # "foo" to epsilon
    '?:foo'   # any symbol to "foo"
    '?:foo'   # "foo" to any symbol
    '?:?'     # any symbol to any symbol
    '?'       # any symbol to the same symbol
    '?:? - ?' # any symbol to any other symbol
    
</nowiki>

Note that unknowns and identities are expanded with the symbols that the expression becomes aware of during its compilation:

 <nowiki>
    
    '?'           # equal to [?]
    '? foo'       # equal to [[?|foo] foo]
    '? foo bar:?' # equal to [[?|foo|bar] foo [bar:?|bar:bar|bar:foo]]
    
</nowiki>

In [[hfst-lookup|HfstLookup]], the epsilon is printed as empty string and unknowns and identities as such and as those symbols that they are matched with (todo: for OL transducers, unknowns on output side are not expanded):

 <nowiki>
    
    >>> echo 'foo:0 bar:? ?' | hfst-regexp2fst > regexp.hfst
    >>> echo 'foobara' | hfst-lookup regexp.hfst
    foobara       @_UNKNOWN_SYMBOL_@a     0,000000
    foobara bara    0,000000
    foobara fooa    0,000000
    
</nowiki>

The same goes for [[hfst-fst2strings|HfstFst2Strings]]:

 <nowiki>
    
    >>> echo 'foo:0 bar:? ?' | hfst-regexp2fst > regexp.hfst
    >>> hfst-strings2fst regexp.hfst
    foobarbar:foobar
    foobarfoo:foofoo
    foobar@_IDENTITY_SYMBOL_@:foo@_IDENTITY_SYMBOL_@
    foobarbar:@_UNKNOWN_SYMBOL_@bar
    foobarfoo:@_UNKNOWN_SYMBOL_@foo
    foobar@_IDENTITY_SYMBOL_@:@_UNKNOWN_SYMBOL_@@_IDENTITY_SYMBOL_@
    foobarbar:barbar
    foobarfoo:barfoo
    foobar@_IDENTITY_SYMBOL_@:bar@_IDENTITY_SYMBOL_@
    
</nowiki>

In [[hfst-strings2fst|HfstStrings2Fst]], unknowns and identities possible, but not expanded and must be separated by spaces (this is true for all special and multi character symbols?).

In [[hfst-sfstpl2fst|HfstSfstPl2Fst]] no unknowns or identities, not part of SFST formalism.
