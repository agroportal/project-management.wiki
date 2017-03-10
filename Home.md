Welcome to AgroPortal documentation wiki.

There are multiple sources for documentation :

* READMEs from each projects: https://github.com/agroportal
* AgroPortal documentation: https://github.com/agroportal/documentation/wiki
* API documentation: http://data.agroportal.lirmm.fr/documentation (the original documentation from the NCBO BioPortal)
* Releases notes : https://github.com/agroportal/documentation/wiki/Release-notes
* Papers cited at the end of Release notes
* NCBO's wiki : https://www.bioontology.org/wiki/index.php/Main_Page

URLs to use:
* UI: http://agroportal.lirmm.fr/
* REST API: http://data.agroportal.lirmm.fr
* Proxy REST API (which allows to use new Annotator features as well as the NCBO Annotator +):
http://services.agroportal.lirmm.fr 
* SPARQL endpoint: http://sparql.agroportal.lirmm.fr/test/

# Notes
To convert documentation from Mardown format to MediaWiki format: [pandoc.org](http://pandoc.org/try/)

* Install it (`sudo apt-get install pandoc` on Ubuntu or [download package](https://github.com/jgm/pandoc/releases/tag/1.17.0.2))
* Use it: `pandoc --from markdown_github --to mediawiki -o output.txt Home.md`
* To properly display source code on your MediaWiki: install the [SyntaxHighlighter extension](https://www.mediawiki.org/wiki/Extension:SyntaxHighlighter)
