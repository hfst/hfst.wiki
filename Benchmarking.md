# Benchmarking HFST on Morphologies and Other Linguistic Applications


## HFST version `3.3.3`

### Morphologies

| *language* | *description* | *fetched from* |
| ---------- | ------------- | -------------- |
| Finnish | OMorFi |  |
| German | Morphisto |  |
| Swedish | Swelex |  |
| Turkish | TrMorph |  |
| Italian | Morph-it |  |
| English | This is an English morphological transducer.  It is meant for analysis, and thus overgenerates by allowing a large number of prefixes and suffixes.  The exceptions lexicon and parts of the main lexicon are based on WordNet 2.0 (see http://wordnet.princeton.edu/wordnet/license/).  The grammar itself is licensed under the Gnu General Public License. |

### The results on different backends

Compilation times given as `[min:sec]`:

| *morphology/backend* | *SFST* | *OpenFst* | *foma* |
| -------------------- | ------ | --------- | ------ |
| Finnish | 2:48 | 7:52 | 1:52 |
| German | 2:12 | 7:45 | 1:33 |
| Swedish | 0:13.1 | 0:49.9 | 0:13.9 |
| Turkish | 0:12.6 | 0:40.6 | 0:05.5 |
| Italian | 0:30.6 | 2:24 | 0:31.9 |
