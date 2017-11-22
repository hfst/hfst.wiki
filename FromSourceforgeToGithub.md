# Move from Sourceforge to Github

## After migration

  * The main page is https://github.com/hfst/.
  * The web page is https://hfst.github.io/.

The main page contains four repositories

| *repository* | *content* |
| ------------ | --------- |
| [hfst](https://github.com/hfst/hfst]) | Everything from folder [hfst3](https://sourceforge.net/p/hfst/code/HEAD/tree/trunk/hfst3/) at Sourceforge repository except folders `new_library`, `old_python` and `NSIS`. |
| [hfst-ospell](https://github.com/hfst/hfst-ospell) | Everything from folder [hfst-ospell](https://sourceforge.net/p/hfst/code/HEAD/tree/trunk/hfst-ospell/) at Sourceforge repository. |
| [hfst-optimized-lookup](https://github.com/hfst/hfst-optimized-lookup) | Everything from folder [hfst-optimized-lookup](https://sourceforge.net/p/hfst/code/HEAD/tree/trunk/hfst-optimized-lookup/) at Sourceforge repository. |
| [hfst.github.io](https://github.com/hfst/hfst.github.io][hfst.github.io) | The web pages that are visible at https://hfst.github.io/. Mostly copied from [web pages](http://hfst.sourceforge.net) at Sourceforge. |

The Sourceforge repository still exists and it is possible to use it. However, the three migrated folders (`hfst`, `hfst-ospell` and `hfst-optimized-lookup`) are locked with `svn` `lock`:

<nowiki>
    
    svn lock -m "Migrate to Github." https://sourceforge.net/p/hfst/code/HEAD/tree/trunk/[hfst3|hfst-ospell|hfst-optimized-lookup]
    
</nowiki>

The migrated commits have the original svn revision number visible, shown by the `git-svn-id`, for example in this [commit](https://github.com/hfst/hfst/commit/859f8da30acd74eb7fc811807c0045f3726932eb).

Bugs reported via Sourceforge bug tracker are migrated as Github issues. Reporting and commenting bugs has been disabled in Sourceforge bug tracker. As the original Sourceforge repository, or most of it, is split into three separate repositories at Github, the bugs are also split among the repositories. As a result, their numbering has changed. The correspondencies are listed [here](https://hfst.github.io/migration-info/sf2git.txt) and [here](https://hfst.github.io/migration-info/git2sf.txt).

The commits are referenced in bug reports and vice versa ("This bug is fixed in revision NNNN.", "This commit fixes bug #NNN.") and the bug reports sometimes also refer to each other ("Relates to bug #NNN.").
TODO: The migrated Github issues will be edited so that bug numbers are changed to corresponding Github issues and references to svn revisions are changed to corresponding git revisions. 


## Using Github

Very basic usage:

<nowiki>
    
    git clone https://github.com/hfst/hfst.git
    
</nowiki>

clones the repository `hfst` in a directory named `hfst`. 

To get newest version:

<nowiki>
    
    git pull
    
</nowiki>

To commit changes in file `FILE`:

<nowiki>
    
    git add FILE
    git commit -m "What changed in file FILE."
    git push origin master
    
</nowiki>


## The migration process

Import trunk:

<nowiki>
    
    mkdir hfst-import
    cd hfst-import
    svn2git --verbose --authors authors.txt --nobranches --notags --metadata --exclude articles \
    --exclude conversion-scripts --exclude debian --exclude hfst-ataq --exclude hfst-macport \
    --exclude hfst-ol-lib-preliminary --exclude hfst-web --exclude lossy-hyper-minimization \
    --exclude ocr-pp-old --exclude ocr-python --exclude under-development --exclude util-scripts \
    --exclude web-demo-bash --exclude xfst-development --exclude hfst3/NSIS \
    --exclude hfst3/new_library --exclude hfst3/old_python svn://svn.code.sf.net/p/hfst/code
    
</nowiki>

For `SUBDIR` in `hfst-ospell`, `hfst-optimized-lookup` and `hfst3`:

<nowiki>
    
    git subtree split -P SUBDIR -b SUBDIR-new
    
</nowiki>

For `SUBDIR` in `hfst-ospell`, `hfst-optimized-lookup` and `hfst3`: create corresponding repositories in github and

<nowiki>
    
    cd ..
    mkdir import-SUBDIR
    cd import-SUBDIR
    git init
    git pull /FULL/PATH/TO/hfst-import-copy SUBDIR-new
    git remote add origin https://github.com/hfst/SUBDIR.git
    git push origin -u master
    
</nowiki>

(From http://stackoverflow.com/questions/359424/detach-subdirectory-into-separate-git-repository/17864475#17864475)

`authors.txt` file lists svn-to-git mappings for users. To find out users in svn, run

<nowiki>
    
    svn log --quiet | grep -E "r[0-9]+ \| .+ \|" | cut -d'|' -f2 | sed 's/ //g' | sort | uniq
    
</nowiki>

The format of `authors.txt` file is something like:

<nowiki>
    
    sfname1 = gitname1 <email>
    sfname2 = gitname2 <email>
    ...
    no_author = no_author <email>
    
</nowiki>

<!-- 
bcroom = briancroom <briancroom@users.noreply.github.com>
eaxelson = eaxelson <eaxelson@users.noreply.github.com>
hardwick = Traubert <sam.hardwick@iki.fi>
hissu = hissu <hissu@users.noreply.github.com>
janiemi = nobody <nobody@example.com>
jezral = TinoDidriksen <mail@tinodidriksen.com>
jonorthwash = jonorthwash <jonorthwash@users.noreply.github.com>
klindenforge = nobody <nobody@example.com>
kuokkala = nobody <nobody@example.com>
maikovich = mikevoets <febrisnorvegia@gmail.com>
mie = flammie <flammie@iki.fi>
moshagen = snomos <snomos@users.noreply.github.com>
mpsilfve = mpsilfve <mpsilfve@users.noreply.github.com>
nikerabbit = Nikerabbit <Nikerabbit@users.noreply.github.com>
pskauppi = nobody <nobody@example.com>
sdrobac = sdrobac <sdrobac@users.noreply.github.com>
spectre360 = ftyers <ftyers@users.noreply.github.com>
unhammer = unhammer <unhammer@fsfe.org>
nobody = nobody <nobody@example.com>
no_author = nobody <nobody@example.com>
-->

Then migrate Sourceforge tickets into Github issues. First [export](https://sourceforge.net/p/hfst/admin/export) the project from SF. Check 'Bugs' and wait for email with download instructions.
The bugs are in file `bugs.json`. You also need to export collaborators from Github with

<nowiki>
    
    curl -H "Authorization: token TOKEN" https://api.github.com/repos/hfst/REPONAME/collaborators > collab.json
    
</nowiki>

where `TOKEN` is an [access token](https://help.github.com/articles/creating-an-access-token-for-command-line-use/). You also need to specify Sourceforge-to-Github mappings in a `usermap.json` file:

<nowiki>
    
    { "sfname1":"githubname1",
    "sfname2":"githubname2",
    ... }
    
</nowiki>

<!--
{ "mie":"flammie",
"eaxelson":"eaxelson",
"hardwick":"Traubert",
"mpsilfve":"mpsilfve",
"moshagen":"snomos",
"jonorthwash":"jonorthwash",
"nikerabbit":"Nikerabbit",
"sdrobac":"sdrobac",
"spectre360":"ftyers",
"bcroom":"briancroom",
"unhammer":"unhammer",
"maikovich":"mikevoets",
"jezral":"TinoDidriksen" }
-->

Now the bug tracker can be exported with [gosf2github](https://github.com/cmungall/gosf2github):

<nowiki>
    
    ./gosf2github.pl -r hfst/hfst-import-candidate -t TOKEN -u usermap.json -a <default_assignee> -c collab.json bugs.json
    
</nowiki>

(Note that `gosf2github` writes each ticket to a tempfile `foo.json` in the current directory, then exports that file and waits for three seconds.)

To filter out tickets, you can modify `gosf2github.pl`:

<nowiki>
    
    # Add variables
    my @exclude_tickets = ();
    my @only_tickets = ();
    
    # and options
    elsif ($opt eq '-x') {
        @exclude_tickets = split / /, shift @ARGV;
    }
    elsif ($opt eq '-o') {
        @only_tickets = split / /, shift @ARGV;
    }
    
    # and these after SKIPPING check
    if ($num ~~ @exclude_tickets) {
        print STDERR "EXCLUDING: $num\n";
        next;
    }
    if ((@only_tickets != 0) and not ($num ~~ @only_tickets)) {
        print STDERR "EXCLUDING: $num\n";
        next;
    }
    
</nowiki>

| *Bugs of repository* | *gosf2github option* |
| hfst-optimized-lookup | -o "154 157 200 223 244 283 299 303" |
| hfst-ospell | -o "151 165 176 188 190 191 202 203 209 214 216 228 230 238 239 286 312 317 331 335" |
| hfst3 | -x "151 154 157 165 176 188 190 191 200 202 203 209 214 216 223 228 230 238 239 244 283 286 299 303 312 317 331 335" |


### Web pages

Note that Github does not support php, so you must set in `Doxyfile`:

<nowiki>
    
    SEARCHENGINE = YES
    SERVER_BASED_SEARCH = NO
    EXTERNAL_SEARCH = NO
    
</nowiki>

The drawback of this is that you can only search symbols, not keywords in text.

### Open questions

   * Folders `articles`, `util-scripts`, `lossy-hyper-minimization` etc.?
   * Should we offer the api documentation for each release of hfst?
   * Should the Github wiki pages be used or do we just link to !KitWiki? (https://github.com/hfst/hfst/wiki, https://github.com/hfst/hfst.github.io/wiki)

Releases can be created in Github too. A zip and tar.gz file is created from the whole master branch. It is possible to include your own files, too.
The releases are named `hfst-hfst-NAME_OF_THE_RELEASE.[zip|tar.gz]`
