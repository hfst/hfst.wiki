
TODO: READ THROUGH AND FIX MEDIAWIKI FORMAT

HfstErzya 
Compiling Erzya automata with HFST 3 tools.

Hfst-lexc 
All lexicons compile with hfst-lexc or foma, so using hfst-lexc -o file in place of lexc's compile-source and hfst-compose-intersect -l file rules -o result in place of read-rules rules, compose-result and save-result result works as usual.

Another way; for f in **/*lexc ; do hfst-lexc -o $f.hfst $f ; done

Hfst-twolc 
The grammars compile with hfst-twolc in the usual way hfst-twolc erzya.twolc -R.

Hfst-xfst 
After making lexc and twolc compilation hfst-xfst or foma will work as drop-in replacement of xfst. (Before it, a syntax error will occur on missing automata files).

Make-nounLex: HFST version of making nouns
Make-nounLex.orig.txt: original noun compilation script

    <nowiki>

    #!/bin/sh
    hfst-lexc -o nounLexcErz.hfst NounErz/nounLexcErz.lexc
    hfst-compose-intersect -l nounLexcErz.hfst nounRulesErz.hfst -o nounLexcErz.lexc.hfst
    
</nowiki>

    <nowiki>
    #!/bin/sh
    ~koskenni/bin/lexc <<§§
    utf8-mode
    compile-source NounErz/nounLexcErz.lexc
    read-rules nounRulesErz.fst
    compose-result
    save-result nounLexcErz.lexc.fst
    quit
    §§
    
</nowiki>