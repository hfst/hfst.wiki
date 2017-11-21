# University pages

How to edit the HFST webpages at http://www.ling.helsinki.fi/kieliteknologia/tutkimus/hfst/:

Go to directory `/web/ling/kieliteknologia/tutkimus/hfst/XML` at `cedi.it.helsinki.fi`.

<nowiki>
    
    Check out the newest version and lock the file: co -l index.xhtml.
    Open the file index.xhtml, edit and save it.
    Run make && make install to get the file index.shtml.
    If everything is ok, check in and unlock the file: ci -u index.xhtml.
    Write comments, end with a period on a line by itself.
    
</nowiki>

Web demos are in folder `/ling/web/cgi-bin/omor`, no version control is needed.
