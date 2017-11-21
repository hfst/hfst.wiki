## Github pages

Webpages at http://hfst.github.io can be edited via [Github repo](https://github.com/hfst/hfst.github.io).

## Old Sourceforge pages

Project page is at https://sourceforge.net/projects/hfst/.

Pages at https://sourceforge.net/projects/hfst/files/?source=navbar can be accessed via e.g. `scp` by connecting to 
`username,hfst@frs.sourceforge.net:/home/frs/project/h/hf/hfst/` (todo: check the folder).

Webpages at http://hfst.sourceforge.net/ can be accessed by connecting to `username,hfst@web.sourceforge.net:` (todo: which folder).

## University pages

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
