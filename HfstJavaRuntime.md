TODO: is this up-to-date?

# HFST Java Runtime 

To run and test binary transducers with java you need to have hfstruntime.jar-file in your classpath. Hfstruntime.jar is not yet publicly available.

## Running Binary Transducer 

<nowiki>
    
    java -jar hfstruntime.jar RunTransducer [--input FILENAME] [--output FILENAME] [--transducer FILENAME]
    [--symbolfile FILENAME] [--iterator CLASSNAME]
    
</nowiki>

## Parameters

<nowiki>
    
    input	File containing strings to be analysed, one inputstring per line (if omitted STDIN is used).
    output	File where analyses will be written (if omitted STDOUT is used).
    transducer	A file containing the input binary transducer.
    symbolfile	File containing symbols used by binary transducer.
    iterator	iterator classname which is used to iterate throught symbolstrings (if omitted default is used).
    
</nowiki>

## Testing Binary Transducer 

<nowiki>
    
    java -jar hfstruntime.jar TestTransducer [--testcase FILENAME] [--output FILENAME] [--transducer FILENAME]
    [--symbolfile FILENAME] [--iterator CLASSNAME]
    
</nowiki>

## Parameters

<nowiki>
    
    testcase	File containing HfstTransducerTestCaseFile to be tested (if omitted, command line testing application will be started)
    output	File where report of given testcase will be written (if omitted STDOUT is used).
    transducer	A file containing the input binary transducer.
    symbolfile	File containing symbols used by binary transducer.
    iterator	iterator classname which is used to iterate throught symbolstrings (if omitted default is used).
    
</nowiki>