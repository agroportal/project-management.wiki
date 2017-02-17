Welcome to AgroPortal documentation wiki.

There are multiple sources for documentation :

* Les README de chaque projets de https://github.com/sifrproject
* La documentation d'AgroPortal : https://github.com/agroportal/documentation/wiki
* La documentation de l'API : http://data.bioportal.lirmm.fr/documentation qui correspond principalement à la documentation fournie par le NCBO BioPortal
* Les Releases notes : https://github.com/sifrproject/bioportal_web_ui/wiki/SIFR-BioPortal-release-notes
* Les papiers mentionnés à la fin des Release notes
* Le wiki du NCBO : https://www.bioontology.org/wiki/index.php/Main_Page

Les URLs a utiliser :
* L'interface utilsateur: http://bioportal.lirmm.fr/
* L'API REST: http://data.bioportal.lirmm.fr
* L'API REST du proxy (qui permet d'accéder aux nouvelles fonctionalités aisni qu'au NCBO Annotator +):
http://services.bioportal.lirmm.fr 
* Le SPARQL endpoint: http://sparql.bioportal.lirmm.fr/test/

# Notes
To convert documentation from Mardown format to MediaWiki format: [pandoc.org](http://pandoc.org/try/)

* Install it (`sudo apt-get install pandoc` on Ubuntu or [download package](https://github.com/jgm/pandoc/releases/tag/1.17.0.2))
* Use it: `pandoc --from markdown_github --to mediawiki -o output.txt Home.md`
* To properly display source code on your MediaWiki: install the [SyntaxHighlighter extension](https://www.mediawiki.org/wiki/Extension:SyntaxHighlighter)
