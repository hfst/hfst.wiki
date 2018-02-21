# Symbols in HFST

A transducer maps strings into strings. Strings are tokenized (i.e. divided) into symbols. Each transition
in a transducer has an input and output symbol. If the input symbol of a transition
matches a symbol of an input string, it is consumed and an output symbol equal to the output symbol
of the transition is produced.

There are some special symbols, including the _epsilon_, _unknown_ and _identity_.
There is also a class of special symbols, called _flag_ _diacritics_. They are of form
`@[PNDRCU][.][A-Z]+([.][A-Z]+)?@`.

The epsilon consumes or produces _no_ _symbol_. The unknown and the identity consume or produce _any_ _symbol_, excluding the epsilon and flag diacritics.

An epsilon on input side consumes no symbol, an epsilon on output side produces no symbol.
An unknown on input side matches any symbol, an unknown on output side produces any symbol. If an unknown is on both sides of a transition, it matches any symbol and produces any symbol _other_ _than_ the one that was matched on the input side. An identity matches any symbol and produces _the_ _same_ symbol. It must always occur on both sides of a transition.

Various tools differ in the way they handle special symbols, both in semantics and outward appearance.

## Tools hfst-fst2txt and hfst-txt2fst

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

or reading and printing transitions in AT&T (or prolog) format (tools [[hfst-txt2fst|HfstTxt2Fst]] and [[hfst-fst2txt|HfstFst2Fst]]):

 <nowiki>
    
    0 1 @_EPSILON_SYMBOL@ @_UNKNOWN_SYMBOL_@ 0.0
    1 2 @_IDENTITY_SYMBOL@ @_IDENTITY_SYMBOL_@ 0.0
    2 0.5
    
</nowiki>

There is also a shorter string for epsilon in AT&T format, `@0@`.

## Regular expressions

The syntax of regular expressions (tools [[hfst-regexp2fst|HfstRegexp2Fst]], [[hfst-xfst|HfstXfst]], [[hfst-lexc|HfstLexc]]) follows the Xerox formalism, where the following symbols are used instead: `0` for epsilon, and `?` for unknown and identity. On either side of a transition, `?` means the unknown. As a single symbol, `?` means identity-to-identity transition. On both sides of a transition `?` means the combination of unknown-to-unknown AND identity-to-identity transitions. If unknown-to-unknown transition is needed, it can be given as the subtraction `[?:? - ?]`. Some examples:

 <nowiki>
    
    0:foo    # epsilon to "foo"
    foo:0    # "foo" to epsilon
    ?:foo    # any symbol (including "foo") to "foo"
    foo:?    # "foo" to any symbol (including "foo")
    ?:?      # any symbol to any symbol
    ?        # any symbol to the same symbol
    ?:? - ?  # any symbol to any other symbol
    
</nowiki>

Note that unknowns and identities are expanded with the symbols that the expression becomes aware of during its compilation:

 <nowiki>
    
    ?            # same as [?]
    ? foo        # same as [[?|foo] foo]
    ? foo bar:?  # same as [[?|foo|bar] foo [bar:?|bar:bar|bar:foo]]
    
</nowiki>

However, remember that unknowns and identities are not expanded with epsilons and flag diacritics:

 <nowiki>
    
    ?               # same as [?]
    ? "@U.FOO.ON@"  # same as [? "@U.FOO.ON@"]
    ?:foo 0:bar     # same as [[?:foo|foo:foo|bar:foo] 0:bar]
    
</nowiki>

Also note that flag diacritics contain `@` so they must be escaped with quotes if used in regular expressions, e.g. `"@U.FOO.ON@"`.

## Tools hfst-lookup and hfst-fst2strings

In [[hfst-lookup|HfstLookup]], the epsilon is printed as empty string and unknowns and identities as such and as those symbols that they are matched with (todo: for OL transducers, unknowns on output side are not expanded):

 <nowiki>
    
    >>> echo 'foo:0 bar:? ?' | hfst-regexp2fst > regexp.hfst
    >>> echo 'foobara' | hfst-lookup regexp.hfst
    foobara       @_UNKNOWN_SYMBOL_@a     0,000000
    foobara bara    0,000000
    foobara fooa    0,000000
    
</nowiki>

In [[hfst-fst2strings|HfstFst2Strings]], epsilon, unknown and identity are pritned as such:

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

In hfst-lookup, flag diacritics are by default _obeyed_ and _not_ _printed_:

<nowiki>
    
    >>> echo '"@U.FOO.ON@" foo:bar "@U.FOO.ON@"' | hfst-regexp2fst > regexp_pass.hfst
    >>> echo '"@U.FOO.ON@" foo:bar "@U.FOO.OFF@"' | hfst-regexp2fst > regexp_fail.hfst
    >>> echo "foo" | hfst-lookup regexp_pass.hfst
    foo     bar     0.000000
    >>> echo "foo" | hfst-lookup regexp_fail.hfstol
    foo     foo+?   inf
    
</nowiki>

In hfst-fst2strings, flag diacritics are by default _neither_ _obeyed_ _nor_ _printed_:

<nowiki>

    >>> echo '"@U.FOO.ON@" foo:bar "@U.FOO.ON@"' | hfst-regexp2fst > regexp_pass.hfst
    >>> echo '"@U.FOO.ON@" foo:bar "@U.FOO.OFF@"' | hfst-regexp2fst > regexp_fail.hfst
    >>> hfst-fst2strings regexp_pass.hfst
    foo:bar
    >>> hfst-fst2strings regexp_pass.hfst --xfst print-flags
    @U.FOO.ON@foo@U.FOO.ON@:@U.FOO.ON@bar@U.FOO.ON@
    >>> hfst-fst2strings regexp_fail.hfst
    foo:bar
    >>> hfst-fst2strings regexp_fail.hfst --xfst obey-flags
    
</nowiki>

## Other tools

In [[hfst-strings2fst|HfstStrings2Fst]], epsilons, unknowns and identities must be separated by spaces. This is true for all special and other multi-character symbols.

In [[hfst-sfstpl2fst|HfstSfstPl2Fst]], unknowns and identities cannot be used as they are not part of the SFST formalism. Also, the symbol for epsilon is `<>` and agreement variables must be used instead of flag diacritics.

In [[hfst-substitute|HfstSubstitute]], all special symbols are supported. For epsilon, unknown and identity, the internal representations (`@_EPSILON_SYMBOL_@` etc.) are recognized. The tool just performs a simple symbol substitution without considering any semantics.

## Tokenization

In regular expressions:

<nowiki>
    
    f o o  # three consecutive transitions with symbols 'f', 'o' and 'o' 
    {foo}  # the same as above
    foo    # one transition with symbol 'foo'
    
</nowiki>

In lookup, the input is tokenized using longest matching but using only symbols that occur on the input side of the transducer.

**Example 1:** we are looking up the string _foo_ in transducer `[foo:bar] | [?:B ?:A ?:R]`. The string is first tokenized as one symbol {'foo'} because such a multicharacter symbol is used on the input side of the transducer. The lookup itself will then match input side of expression `[foo:bar]` and produce the output _bar_. (If the input had been tokenized as {'f','o','o'}, the result would have been _BAR_. However, multicharacter symbols take a higher precedence - that is why they are used in the first place.) On the other hand, the input _foofoofoo_ will produce the output _BAR_ because it will be tokenized as {'foo','foo','foo'} and match input side of expression `[?:B ?:A ?:R]`.

**Example 2:** we are looking up the string _foo_ in transducer `[f:0 o:0 o:foo]`. The string is first tokenized as {'f','o','o'} because they are the only symbols that occur on the *input* side of the transducer. The lookup itself will then match the whole expression and produce the output _foo_. (If the input had been tokenized as one symbol {'foo'}, it would not have matched the expression - both Xerox's xfst and hfst-xfst consider that this would not be the correct interpretation).

**Example 3:** we are looking up the string _foo_ in transducer `[foo:bar]|[f:B o:A o:R]`. The string is first tokenized as one symbol {'foo'} which will match the input side of expression `[foo:bar]` and produce the output _bar_. The part `[f:B o:A o:R]` is basically redundant in this expression from the point of view of lookup.  
