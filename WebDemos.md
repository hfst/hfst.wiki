# Demo Outline

*(TODO: migrate demos to Korp annotation lab and taito server and check that they work as intended. When this is done, you can link to Korp from this page and show this page on wiki sidebar.)*

The analyzer and generator [demos on the internet](http://www.ling.helsinki.fi/cgi-bin/omor/omordemo.bash) 
are intended to demonstrate our capabilities to morphologically analyze and generate various languages.
Some of the languages also contain a component for guessing paradigms of unknown words in the language.

Ideally, all language related information is encoded in the transducers: 
*OmorXXAnalyser*, *OmorXXGuesser* and *OmorXXGenerator* 
(where XX is the language code) run with the *hfst* software. 
However, the lexicographer may have created language-specific components for some other purpose 
that can be reused, in which case the HAnalyse, HGuess and HGenerate methods may be implemented 
as language dependent shell scripts transforming the existing output to the required format. 
In this case, the shell scripts are better named e.g. _OmorXXAnalyse_, _OmorXXGuess_ and _OmorXXGenerate_, 
but they are still expected to take the same input and produce output in the same format as the generic methods. 

Below is a specification of the two demos depending on whether the language 
has a statistical paradigm guessing component.

## No Guessing Component

### Analysis

Input: kokeilla

Output:

| *base form + paradigm tags* | *analysis tags* |
| --------------------------- | --------------- |
| koe `48-d` | _nominal, plural, adessive_ |
| kokeilla `67` | _verb, active, a-infintive, singular, lative_ |
| kokeilla `67` | _verb, passive, indicative, present, 4th person, negative_ |
| kokki `5-a`  | _nominal, plural, adessive_ |

Method:

<nowiki>
    
    HAnalyse(Word,OmorXXAnalyser)
    
</nowiki>

See: [[HAnalyseMethod][HAnalyse]]

### Generation

Input: kokeilla

Output:

| *base form + paradigm tags* | *model forms* |
| --------------------------- | ------------- |
| kokeilla `67` | _kokeilla, kokeilen, kokeili, kokeilisi, kokeillee, kokeilkoon, kokeillut, kokeiltiin_ |

Method:

<nowiki>
    
    for Analysis in HAnalyse(Word,OmorXXAnalyser): 
        if Analysis.baseform=Word.baseform and not [Analysis.baseform, Analysis.paradigm] in Output: 
            Output = Output + [[Analysis.baseform, Analysis.paradigm]]
            HGenerate(Analysis,OmorXXGenerator)
    
</nowiki>

NOTE. A word form may have several analyses with an identical base form and paradigm combination, for which only one model word is output 

See: [[HGenerateMethod][HGenerate]]

## With guessing component

### Analysis

Input: xkokeilla

Output:

| *base form + paradigm tags* | *analysis tags* |
| --------------------------- | --------------- |
| xkoe `48-d` | _nominal, plural, adessive_ |
| xkokeilla `67` | _verb, active, a-infintive, singular, lative_ |
| xkokeilla `67` | _verb, passive, indicative, present, 4th person, negative_ |
| xkokki `5-a`  | _nominal, plural, adessive_ |
| ... | |

Method:

<nowiki>
    
    Analyses = HAnalyse(Word,OmorXXAnalyser)
    if not Analyses: 
        HGuess(Word,OmorXXGuesser)
    
</nowiki>

See: [[HGuessMethod][HGuess]], [[HAnalyseMethod][HAnalyse]]

### Generation

Input: xkokeilla

Output:

| *base form + paradigm tags* | *model forms* |
| --------------------------- | ------------- |
| xkokeilla `67` | _xkokeilla, xkokeilen, xkokeili, xkokeilisi, xkokeillee, xkokeilkoon, xkokeillut, xkokeiltiin_ |

Method:

<nowiki>
    
    Analyses = HAnalyse(Word,OmorXXAnalyser)
    if not Analyses : 
        for Analysis in HGuess(Word,OmorXXGuesser): 
            if Analysis.baseform=Word.baseform and not [Analysis.baseform, Analysis.paradigm] in Output: 
                Output = Output + [[Analysis.baseform, Analysis.paradigm]]
                HGenerate(Analysis,OmorXXGenerator)
    else:
        for Analysis in Analyses: 
            if Analysis.baseform=Word.baseform and not [Analysis.baseform, Analysis.paradigm] in Output: 
                Output = Output + [[Analysis.baseform, Analysis.paradigm]]
                HGenerate(Analysis,OmorXXGenerator)
    
</nowiki>

NOTE. A word form may have several analyses with an identical base form and paradigm combination, for which only one model word is output 

See: [[HAnalyseMethod][HAnalyse]], [[HGuessMethod][HGuess]], [[HGenerateMethod][HGenerate]]

## On Equivalent Base Forms

The demo only prints unique Output lines for unique base form and paradigm combinations, but it is up to the lexicographer to decided what base forms are equivalent.

A lexicon may give several analyses for a word form, e.g. "talonpojan":

<nowiki>
    
    talon<wb>poika<noun><10><d><sg><gen>
    talonpoika<noun><10><d><sg><gen>
    talo<sg><gen>poika<noun><10><d><sg><gen>
    talonpoika<noun><10><d><sg><acc>
    
</nowiki>

If the lexicographer wishes these to be considered equivalent, the lexicon output should be unified in [[HAnalyseMethod][HAnalyse]] (or in that case preferably _OmorXXAnalyse_), outputting e.g.

<nowiki>
    
    <base>talonpoika</base> <par><10><d></par> <anl><noun><sg><gen></anl>
    <base>talonpoika</base> <par><10><d></par> <anl><noun><sg><acc></anl>
    
</nowiki>

The lines will be interpreted by !HDemo as:

<nowiki>
    
    Analysis.baseform='talonpoika'  Analysis.paradigm='<10><d>'  Analysis.tags='<noun><sg><gen>'
    Analysis.baseform='talonpoika'  Analysis.paradigm='<10><d>'  Analysis.tags='<noun><sg><acc>'
    
</nowiki>

It is possible to indicate word and morpheme boundaries in [[HAnalyseMethod][HAnalyse]] with a '|' without affecting the interpretation of the analysis:

<nowiki>
    
    <base>talon|poika</base> <par><10><d></par> <anl><noun><sg><gen></anl>
    
</nowiki>

This line will also be interpreted by !HDemo as:

<nowiki>
    
    Analysis.baseform='talonpoika'  Analysis.paradigm='<10><d>'  Analysis.tags='<noun><sg><gen>'
    
</nowiki>

## Web Demo API Interface

The following code is used for calling the web interface:

<nowiki>
    
    #! /usr/bin/env python
    # -*- coding: utf8 -*-
    
    from omorcgidemo import *
    
    def main():
        initialize_variables(
            analyser         = './OMorFiAnalyser',
            generator        = './OMorFiGenerator',
            guesser          = './OMorFiGuesser',
            language         = 'Finnish',
            lang_code        = 'fi',
            title            = 'Omorfi - Demo of Finnish Morphology',
            lexicon_source   = 'http://kaino.kotus.fi/sanat/nykysuomi/',
            lexicon_name     = 'Nykysuomen sanalista',
            script           = 'omorfi-cgi-demo.py')
        interact()
    
    main()
    
</nowiki>

