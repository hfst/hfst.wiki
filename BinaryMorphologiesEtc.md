# Binary transducer resources

This is a list of dictionaries and other language models or rulesets compiled and usable with HFST tools.

## Morphological analysers
 
For morphologically simple languages a dictionary can be made of a word-form list 
which can be compiled to an HFST transducer with the simple tool [[hfst-fst2strings|HfstFst2Strings]].
More complex morphologies require tools that support more elaborate formalisms,
e.g. [[LexC|HfstLexc]], [[TwolC|HfstTwolc]], [[Xfst|HfstXfst]] or [[SFST-PL|HfstSfstPl2Fst]].

HFST tools contain clones for all xerox finite-state morphology tools: hfst-lexc, hfst-twolc, hfst-xfst and hfst-compose-intersect. 
This listing shows the freely available language descriptions that have been compiled on these HFST tools.

The HFST tools also contain a parser for SFST-PL formalism, copied verbatim from also freely available SFST tools, called hfst-sfstpl2fst
This list contains all free SFST morphologies that compile with HFST port.

Ready-compiled versions of the morphologies listed here are currently available in 
[old HFST Sourceforge download pages](http://sourceforge.net/projects/hfst/files/morphological-transducers/).

| *Language* | *Original source* | *Licence* | *HFST download* | *Compilation notes* |
| ---------- | ----------------- | --------- | --------------- | ------------------- |
| [it] Italian | [Morph-It](http://dev.sslmit.unibo.it/linguistics/morph-it.php) | LGPL | | needs preprocessing, then `hfst-strings2fst` |
| [fr] French | [Morphalou](http://www.cnrtl.fr/lexiques/morphalou/) | Restricted non-free | | needs preprocessing, then `hfst-strings2fst` |
| [se,smj,sma,smn,sms,sjd] Sámi (Northern, Lule, Southern, Inari, Skolt, Kildin) | [Giellatekno svn](http://giellatekno.uit.no/doc/infra/anonymous-svn.html]) | GPL | | `make hfst` works, otherwise Xerox tools will be used |
| [fi] Finnish | [Omorfi homepages](http://home.gna.org/omorfi/) | GPLv3 | [Omorfi downloads](http://download.gna.org/omorfi/) | [[HfstFinnish]] | 
| [de] German | [Morphisto homepages](http://code.google.com/p/morphisto/) | GNU lesser GPL | | `hfst-sfstpl2fst` |
| [kl] Greenlandic | [University of Tromsø SVN](https://victorio.uit.no/langtech/trunk/st/kal/src/) | Unknown | | Replace xfst with `foma` or `hfst-xfst` |
| [myv] Erzyan | [Giellatekno svn](https://victorio.uit.no/langtech/trunk/kt/myv/) | Unknown | | [[HfstErzya]] |
| [tr] Turkish | [TRMorph](http://www.let.rug.nl/~coltekin/trmorph/) | GPL | | `hfst-sfstpl2fst` |
| [sv] Swedish | see below | [CC ShareAlike 1.0](http://creativecommons.org/licenses/sa/1.0/legalcode) | [HFST SF downloads](http://sourceforge.net/projects/hfst/files/morphological-transducers/) | needs preprocessing, then `hfst-sfstpl2fst` |
| [es] Spanish (verbs) | - | GPL | - | `hfst-lexc` | 

### Swelex

The Swelex morphological analyser for Swedish is based on [Den stora svenska ordlistan](http://dsso.se/)
(copyright (c) 2003 Tom Westerberg) and is distributed under the Creative Commons ShareAlike 1.0
[license](http://creativecommons.org/licenses/sa/1.0/legalcode).

The Swelex sources and ready compiled transducers can be fetched from the
[HFST SF pages](http://sourceforge.net/projects/hfst/files/morphological-transducers/).
The Swelex file is named `hfst-swedish.tar.gz`.

The file `swedish.hfst` contains the morphology in the standard hfst format
and `swedish.hfst.ol` in the optimized lookup format.
The directory `src` contains Krister Lindén's scripts to build Swelex.


## Dictionaries (for spell-checking)

There're preliminary scripts for converting hunspell dictionaries to HFST automata. While hunspell dictionary format was later extended for morphological analyses, majority of dictionaries do not take advantage of this and it is not yet implemented for HFST.


| *Language* |
| ---------- |
| [pt-BR] Portugese (Brazil) |
| [pl] Polish |
| [cs] Czech |
| [hu] Hungarian |
| [se] Northern S\'{a}mi |
| [sl] Slovak |
| [nl] Dutch |
| [gsc] Gascon |
| [af] Afrikaans |
| [is] Icelandic |
| [el] Greek |
| [it] Italian |
| [gu] Gujarati |
| [lt] Lithuanian |
| [en-GB] English (Great Britain) |
| [de] German |
| [] Croatian |
| [es] Spanish |
| [ca] Catalan |
| [sl] Slovenian |
| [] Faeroese |
| [fr] French |
| [sv] Swedish |
| [en-US] English (U.S.) |
| [et] Estonian |
| [pt] Portugese (Portugal) |
| [] Irish |
| [] Friulian |
| [] Nepalese |
| [th] Thai |
| [] Esperanto |
| [il] Hebrew |
| [bg] Bengali |
| [] Frisian |
| [ia] Interlingua |
| [] Persian |
| [] Indonesian |
| [] Azerbaijani |
| [] Hindi |
| [] Amharic |
| [] Chichewa |
| [] Kashubian |



## Hyphenation patterns

The [hyphenation patterns of TeX](http://tug.org/tex-hyphen/#introduction) system can be compiled to regular finite-state automata and used with HFST tools. Here's the list of those.

| *Language* |
| ---------- |
| [no] Norwegian |
| [de-1996] German (Germany, 1996) |
| [de-1901] German (Germany, 1901) |
| [nl] Dutch |
| [en-GB] English (Great Britain) |
| [] Irish |
| [en-US] English (U.S.) |
| [hu] Hungarian |
| [sv] Swedish |
| [is] Icelandic |
| [et] Estonian |
| [ru] Russian |
| [cs] Czech |
| [] Ancient Greek |
| [uk] Ukrainian |
| [da] Danish |
| [sl] Slovak |
| [si] Slovenian |
| [es] Spanish |
| [fr] French |
| [ia] Interlingua |
| [el-polyton] Greek (Polyton) |
| [] Upper Sorbian |
| [gl] Galician |
| [ro] Romanian |
| [] Mongolian |
| [fi] Finnish |
| [ca] Catalan |
| [el-monoton] Greek (Monoton) |
| [] Serbian |
| [] Serbocroatian |
| [] Sanskrit |
| [] Croatian |
| [] Coptic |
| [] Latin |
| [bg] Bulgarian |
| [pt] Portuguese |
| [] Basque |
| [id] Indonesian |
| [tr] Turkish |
| [zh-Latn] Chinese (Pinyin) |
