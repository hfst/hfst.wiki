# Creating spell-checkers

Creating spell-checkers from HFST-based dictionaries is relatively simple. These spell-checkers can easily be integrated to systems like OpenOffice.org, enchant, Mac OS spell service etc.

To begin you need a language model, that is, a dictionary. The following styles of dictionaries are easily supported in HFST:

  * lexc, twolc, xfst
  * hunspell
  * word list
  * finite-state automaton from another source

Here is a brief recap on how to compile such

## Xerox lexc, twolc and xfst

  * Use [[hfst-lexc|HfstLexc]] to compile lexc files.
  * Use [[hfst-twolc|HfstTwolc]] to compile twolc files.
  * Use [[hfst-compose-intersect|HfstComposeIntersect]] to combine lexc lexicons and twolc rules.
  * Use [[hfst-xfst|HfstXfst]] to compile xfst scripts. If the script isn't self-contained you may need to modify it.
  * Use [[hfst-project|HfstProject]] _-p output_ to extract dictionary from the morphological analyser. Remember that in HFST tools the morphological analyser created in xerox style is by default a generator.

## Hunspell dictionaries

N.B: hunspell compilation is preliminary
   
  * Use hunspell-aff2lexc+twolc to translate affix file to lexicon and rules.
  * Use hunspell-dic2lexc to translate dictionary to lexicon.
  * Use hfst-lexc to compile dictionary and affixes.
  * Use hfst-twolc to compile deletion rules.
  * Use hfst-compose-intersect to compose rules to lexicon.
  * Use hfst-project -p lower to create dictionary.

## Wordlist dictionaries

  * Use [[hfst-strings2fst|HfstFst2Strings]] to create dictionary.
  * That is all.

## Edit distance

  * Use [[hfst-txt2fst|HfstTxt2Fst]] on attached edit-distance-1 to generate edit distance error model.
  * Use [[hfst-repeat|HfstRepeat]] to generate larger edit distances.

## Hunspell error models

When using hunspell compilers, you can use hunspell's own error models instead of basic edit distance.

  * Use [[hfst-*|Command-Line-Tools]] tools to compile and combine models.

## Wrapping up spell-checker

Version 0.1.1 of [hfst-ospell](https://github.com/hfst/hfst-ospell/wiki) and relative versions of voikko require a directory _$prefix/lib/voikko/2/mor-hfst-$LL/_ containing:

  * spl.hfstol: The dictionary to check correct spelling from; use [[hfst-fst2fst|HfstFst2FSt]] to generate this from dictionary
  * err.hfstol: The error model applied in correction; use [[hfst-fst2fst|HfstFst2Fst]] to generate this from error model
  * alphabet.hfstol: letters used in words of the language in dictionary; use [[hfst-fst2fst|HfstFst2Fst]] to generate this from error model
  * sug.hfstol: The dictionary for suggestions; use [[hfst-fst2fst|HfstFst2Fst]] to generate this from dictionary 
  * voikko-fi_FI.pro: some metadata; use attached template
