  * [[Command Line Tools|Command-Line-Tools#command-line-tools]]
    * [[Tools grouped by their purpose|Command-Line-Tools#tools-grouped-by-their-purpose]]
    * [[Alphabetical list of all tools|Command-Line-Tools#alphabetical-list-of-all-tools]]

# Command line tools

We offer a collection of command line tools that can create, operate and print transducers using the HFST interface. Tools can be downloaded and installed as told on our [[download page|Download-And-Install]]. After you have installed the tools, you may want to try a [[quick start|Quick-Start-to-Tools]]. The individual tool pages give more information about the purpose and usage of a tool. For more in-depth coverage about the way parameters and streams are handled among different tools, see [[CommandLineToolsUsage]].

## Tools grouped by their purpose

### Compile and Test Transducers 
 * [[hfst-xfst|HfstXfst]]: Compile files in xfst language into HFST transducers.

### Compile Lexicon to Transducer 
 * [[hfst-lexc|HfstLexc]]: Compile lexicon files in Xerox Lexc formalism into an HFST transducer.

### Compile Rules to Transducers 
 * [[hfst-twolc|HfstTwolc]]: Compile a two-level grammar in Xerox Twolc formalism into an HFST transducer.

### Compose Lexicon with Rules 
 * [[hfst-compose-intersect|HfstComposeIntersect]]: Compute the intersecting composition of a lexicon transducer and rule transducers.

### Use Finite-State Calculus to Create Transducers 
 * [[hfst-regexp2fst|HfstRegexp2Fst]]: Compile regular expressions into HFST transducers.
 * [[hfst-sfstpl2fst|HfstSfstPl2Fst]]: Compile files in SFST programming language into HFST transducers.

### Perform Spell Checking 
 * [hfst-ospell](https://github.com/hfst/hfst-ospell/wiki): Spell check using HFST finite-state automata. Currently this is a separate tool not included in HFST command line tool set.

### Process Text Input
  * [[hfst-proc|HfstProc]]: Perform morphological analysis and generation with finite state transducers.
  * [[hfst-tokenize|HfstTokenize]]: Tokenize text input.
  * [[hfst-pmatch|HfstPmatch]]: Perform matching/transformation on text streams with a RTN system.
  * [[hfst-pmatch2fst|HfstPmatch2Fst]]: Compile regular expressions into transducer(s) for use with [[hfst-pmatch|HfstPmatch]].
  * [[hfst-tag|HfstTag]]: Tag a text file using an hfst tagger.
  * [[hfst-train-tagger|HfstTrainTagger]]: Compile training data file into an hfst part-of-speech tagger.

### Testing Functions 
 * [[hfst-lookup|HfstLookup]]: Fast look-up of strings in a transducer.
 * [[hfst-compare|HfstCompare]]: Compare two transducers for equivalence.
 * [[hfst-summarize|HfstSummarize]]: Calculate the properties of a transducer.
 * [[hfst-optimized-lookup|HfstOptimizedLookup]]: Fast look-up of strings in an optimized transducer.
 * [[hfst-traverse|HfstTraverse]]: Inspect states and transitions of a transducer.
 * [[hfst-pair-test|HfstPairTest]]: Test a Twol rule file using correspondences of strings.

### Convert between Pair Strings and Transducers 
 * [[hfst-strings2fst|HfstStrings2Fst]]: Compile string pairs and pair-strings into transducers.
 * [[hfst-fst2strings|HfstFst2Strings]]: Display the strings recognized by a transducer.

### Convert between Binary and Text Format 

The text format is an easy solution for carrying information to another set of tools or for debugging.

 * [[hfst-fst2txt|HfstFst2Txt]]: Print transducer in AT&T tabular format.
 * [[hfst-txt2fst|HfstTxt2Fst]]: Convert AT&T tabular format into a binary transducer

### Convert between Binary Formats 
Some functionalities may assume that they always get weighted or unweighted input transducers, and unweighted transducers may speed up the processing when weights are not needed.

 * [[hfst-fst2fst|HfstFst2Fst]]: Convert between HFST, OpenFst, SFST and foma transducers.

### Basic Algebraic Operations 

 * [[hfst-compose|HfstCompose]]: Compose two transducers.
 * [[hfst-concatenate|HfstConcatenate]]: Concatenate two transducers.
 * [[hfst-conjunct|HfstConjunct]]: Conjunct two transducers.
 * [[hfst-disjunct|HfstDisjunct]]: Disjunct two transducers.
 * [[hfst-invert|HfstInvert]]: Invert a transducer.
 * [[hfst-project|HfstProject]]: Project a transducer towards input or output level.
 * [[hfst-repeat|HfstRepeat]]: Repeat a transducer.
 * [[hfst-reverse|HfstReverse]]: Reverse a transducer.
 * [[hfst-substitute|HfstSubstitute]]: Replace symbols with symbols or transitions with a transducer.
 * [[hfst-subtract|HfstSubtract]]: Subtract two transducers.

### Optimizing Functions 

 * [[hfst-determinize|HfstDeterminize]]: Determinize a transducer.
 * [[hfst-minimize|HfstMinimize]]: Minimize a transducer.
 * [[hfst-remove-epsilons|HfstRemoveEpsilons]]: Remove epsilon transitions from a transducer.
 * [[hfst-push-weights|HfstPushWeights]]: Push weights of a transducer towards initial or final state(s).
 * [[hfst-prune-alphabet|HfstPruneAlphabet]]: Remove symbols not present in any transitions.

### Operate on Transducer Archives 

 * [[hfst-head|HfstHead]]: Read n first transducers from input.
 * [[hfst-tail|HfstTail]]: Read n last transducers from input.
 * [[hfst-split|HfstSplit]]: Split many transducers in separate files.
 * [[hfst-multiply|HfstMultiply]]: Use first transducer repeatedly.

### Miscellaneous tools

  * [[hfst-affix-guessify|HfstAffixGuessify]]: Create weighted affix guesser from automaton.
  * [[hfst-edit-metadata|HfstEditMetadata]]: Set values of properties in transducer headers.
  * [[hfst-format|HfstFormat]]: Give the implementation format of transducer input.
  * [[hfst-grep|HfstGrep]]: Search for PATTERN in each FILE or standard input.
  * [[hfst-guess|HfstGuess]]: Use a guesser (and generator) to guess analyses or inflectional paradigms of unknown words.
  * [[hfst-guessify|HfstGuessify]]: Compile a morphological analyzer into a guesser and generator.
  * [[hfst-info|HfstInfo]]: Print known data of HFST library.
  * [[hfst-name|HfstName]]: Name or print the name of each transducer in input.
  * [[hfst-reweight|HfstReweight]]: Reweight transducer weights simply.
  * [[hfst-shuffle|HfstShuffle]]: Shuffle two transducers.


## Alphabetical list of all tools

| *Tool* | *Purpose* |
| --------- | --------- |
| [[hfst-affix-guessify\|HfstAffixGuessify]] | Create weighted affix guesser from automaton. |
| [[hfst-calculate\|HfstSfstPl2Fst]] | An alias for [[hfst-sfstpl2fst\|HfstSfstPl2Fst]]. |
| [[hfst-compare\|HfstCompare]] | Compare two transducer inputs for equivalence. |
| [[hfst-compose\|HfstCompose]] | Compose two transducer inputs pairwise. |
| [[hfst-compose-intersect\|HfstComposeIntersect]] | Compute the intersecting composition of a lexicon transducer and rule transducers. |
| [[hfst-concatenate\|HfstConcatenate]] | Concatenate two transducer inputs pairwise. |
| [[hfst-conjunct\|HfstConjunct]] | Conjunct (intersect) two transducer inputs pairwise. |
| [[hfst-determinize\|HfstDeterminize]] | Determinize transducer input. |
| [[hfst-disjunct\|HfstDisjunct]] | Disjoin (calculate the union of) two transducer inputs pairwise. |
| [[hfst-edit-metadata\|HfstEditMetadata]] | Set values of properties in transducer headers. |
| [[hfst-format\|HfstFormat]] | Give the implementation format of transducer input. |
| [[hfst-fst2fst\|HfstFst2Fst]] | Convert between HFST, OpenFst, SFST and foma transducers. |
| [[hfst-fst2strings\|HfstFst2Strings]] | Display the strings recognized by a transducer. |
| [[hfst-fst2txt\|HfstFst2Txt]] | Print transducer in AT&T tabular format. |
| [[hfst-grep\|HfstGrep]] | Search for pattern in each FILE or standard input. |
| [[hfst-guess\|HfstGuess]] | Use a guesser (and generator) to guess analyses or inflectional paradigms of unknown words. |
| [[hfst-guessify\|HfstGuessify]] | Compile a morphological analyzer into a guesser and generator. |
| [[hfst-head\|HfstHead]] | Take N first transducers in transducer input. |
| [[hfst-info\|HfstInfo]] | Print known data of HFST library. |
| [[hfst-invert\|HfstInvert]] | Invert each transducer in input. |
| [[hfst-lexc\|HfstLexc]] | Compile lexicon files in Xerox Lexc formalism into an HFST transducer. |
| [[hfst-lookup\|HfstLookUp]] | Fast look-up of strings in a transducer. |
| [[hfst-minimize\|HfstMinimize]] | Minimize transducer input. |
| [[hfst-multiply\|HfstMultiply]] | Use first transducer of an archive repeatedly. |
| [[hfst-name\|HfstName]] | Name or print the name of each transducer in input. |
| [[hfst-optimized-lookup\|HfstOptimizedLookup]] | Run a transducer on standard input (one word per line) and print analyses. Going to be replace by the more generic [[hfst-lookup\|HfstLookUp]]. |
| [hfst-ospell](https://github.com/hfst/hfst-ospell/wiki) | Spell check using HFST finite-state automata. This is a separate tool not included in HFST command line tool set. |
| [[hfst-pair-test\|HfstPairTest]] | Test a Twol rule file using correspondences of strings. |
| [[hfst-pmatch\|HfstPmatch]] | Perform matching/transformation on text streams with a RTN system. |
| [[hfst-pmatch2fst\|HfstPmatch2Fst]] | Compile regular expressions into transducer(s) for use with [[hfst-pmatch\|HfstPmatch]]. |
| [[hfst-proc\|HfstProc]] | Perform morphological analysis and generation with finite state transducers. |
| [[hfst-project\|HfstProject]] | Project a transducer towards input or output level. |
| [[hfst-prune-alphabet\|HfstPruneAlphabet]] | Remove symbols from the alphabet of a transducer that do not occur in any of the transitions. |
| [[hfst-push-weights\|HfstPushWeights]] | Push weights of a transducer towards initial or final state(s). |
| [[hfst-regexp2fst\|HfstRegexp2Fst]] | Convert regular expression(s) into transducer output. |
| [[hfst-remove-epsilons\|HfstRemoveEpsilons]] | Remove epsilons from transducer input. |
| [[hfst-repeat\|HfstRepeat]] | Repeat a transducer from N to M times. |
| [[hfst-reverse\|HfstReverse]] | Reverse each transducer in input. |
| [[hfst-reweight\|HfstReweight]] | Reweight transducer weights simply. |
| [[hfst-sfstpl2fst\|HfstSfstPl2Fst]] | Compile files in SFST programming language into HFST transducers. |
| [[hfst-shuffle\|HfstShuffle]] | Shuffle two transducers. |
| [[hfst-split\|HfstSplit]] | Write each transducer in the input into a separate file. |
| [[hfst-strings2fst\|HfstStrings2Fst]] | Compile string pairs and pair-strings into transducers. |
| [[hfst-subtract\|HfstSubtract]] | Subtract pairwise two transducer inputs. |
| [[hfst-substitute\|HfstSubstitute]] | Substitute transition(s) in each input transducer with another transition(s) or a transducer. |
| [[hfst-summarize\|HfstSummarize]] | Print general information of a transducer. |
| [[hfst-tag\|HfstTag]] | Tag a text file using an hfst tagger. |
| [[hfst-tail\|HfstTail]] | Take N last transducers in the input. |
| [[hfst-tokenize\|HfstTokenize]] | Tokenize text input. |
| [[hfst-train-tagger\|HfstTrainTagger]] | Compile training data file into an hfst part-of-speech tagger. |
| [[hfst-traverse\|HfstTraverse]] | Walk through the transducer arc by arc. |
| [[hfst-twolc\|HfstTwolC]] | Compile a two-level grammar in Xerox Twolc formalism into an HFST transducer. |
| [[hfst-txt2fst\|HfstTxt2Fst]] | Convert AT&T tabular format into a binary transducer. |
| [[hfst-xfst\|HfstXfst]] | Compile XFST scripts or use XFST commands in interactive mode. |