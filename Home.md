# Welcome!

### What is Bitextor?

Bitextor is a free/open-source tool for automatically harvesting bitexts from the Internet, which is currently in its development for **6.0 version**. It is a highly modular tool, consisting of a collection of scripts, that works by downloading an entire website (applying a filter to download only those files written in HTML/XML) and comparing every pair of files. It uses a bilingual lexicon for preliminary detecting candidate pairs of documents. Then, a filter based on several features of the documents downloaded is applied for producing the collection of aligned documents. Finally, the documents are aligned at the level of segments.

The objective of this application is to provide a simple way to obtain bilingual corpora in a semi-supervised way to train machine translation systems or to obtain translation memories to support computer-aided translation.


### Who develops Bitextor?

Bitextor is a project of the Department of Software and Computing Systems (University of Alacant) and the company [Prompsit Language Engeneering](http://www.prompsit.com/). The initial version (1.0) was developed by Enrique Sánchez Villamil. The tool has been re-implemented and redesigned along the time, and the current version (5.0) has been developed and is maintained by:

* Leopoldo Pla Sempere <lpla@dlsi.ua.es>,
* Jorge Ferrández Tordera <jferrandez@prompsit.com>,
* Sergio Ortiz Rojas <sergio@prompsit.com>,
* Miquel Esplà Gomis <mespla@dlsi.ua.es>, and
* Mikel L. Forcada <mlf@dlsi.ua.es>.


### Downloads

Bitextor can be downloaded from the [Bitextor Github web page](https://github.com/bitextor/bitextor). The code is available under [General Public License v3](http://www.gnu.org/copyleft/gpl.html) at the [GIT server of the project](https://github.com/bitextor/bitextor.git).


### Requirements

Autotools are necessary for building and installing the project. Tools javac and jar are needed for building Java dependencies, and the virtual machine of Java is needed for running them. In addition, a c++ compiler is required for compiling. Most of the scripts in bitextor are written in Python. Because of this, it is necessary to also install Python 2. All these tools are available in most Unix-based operative systems repositories.

Some external Python libraries should also be installed before starting the installation of bitextor:

* **python-Levenshtein**: Python library for computing the Levenshtein edit-distance.
* **langid**: Python library for plain text language detection.
* **regex**: Python package for regular expressions in Python.
* **NLTK**: Python package with natural language processing utilities.
* **numpy**: Python package for scientific computing with Python.
* **keras and tensorflow**: Python package for implementing neural networks for deep learning.
* **h5py**: Pythonic interface to the HDF5 binary data format.
* **python-magic**: Python interface for the magic library, used to detect files' format (install from apt or source code in https://github.com/threatstack/libmagic/tree/master/python, not from pip: it has a different interface).
*  **iso-639**: Python package to convert between language names and ISO-639 codes

Also, Bitextor modules have alternative implementations from other pipelines, which have these dependencies:
* **bs4**: BeautifulSoup4 is a Python package for HTML/XML processing and cleaning
* **html2txt**: text extractor from HTML, created by Aaron Swartz
* **cld2**: Chromium language detector, by Google. Install through pip package `cld2-cffi`
* **httrack**: HTTrack is a free and easy-to-use offline browser utility

The easiest way to install these python libraries is using the Python tool [pip](https://pypi.python.org/pypi/pip). For installing the three libraries at the same time, you can simply run:

~~~~~~
 user@pc:~$ sudo apt install automake gawk openjdk-8-jdk python-pip python-magic httrack
 user@pc:~$ sudo pip install langid python-Levenshtein regex nltk numpy h5py keras tensorflow iso-639 bs4 html2txt cld2-cffi
~~~~~~

For system libraries and tools we used apt because we are in a Debian-like environment. In case you have another package manager, just run the equivalent installation with it, but we cannot ensure that the versions and interfaces match the Debian ones, or even exist. In case of any problem, just search how to install automatke, gawk, Java JDK (Oracle or OpenJDK), pip (with get_pip.py) and libmagic with Python interface (https://github.com/threatstack/libmagic/tree/master/) in your distribution or from source code.

Most of these pip packages are also available in the repositories of many Unix-based systems.

In addition to these Python libraries, the tool [Apertium](http://www.apertium.org/) may be necessary if you plan to use lemmatisation with bitextor crawl websites containing texts in highly inflective languages. If you do not need this functionally, just use the option *--without-apertium* when running the configuration script.

### Installing Bitextor

To install bitextor from a released and packaged code, you will first need to run the script 'configure', which will identify the location of the external tools used. Then the code will be compiled and installed by means of the command 'make':

~~~~~~
 user@pc:~$ ./configure
 user@pc:~$ make
 user@pc:~$ sudo make install
~~~~~~

Although, if you have checked out the latest revision from the Github git server through (use the `--recurse-submodules` option to download all dependencies that are not installable through `apt` or `pip`)

~~~~~~
user@pc:~$ git clone --recurse-submodules https://github.com/bitextor/bitextor.git
~~~~~~

you should type instead

~~~~~~
 user@pc:~$ ./autogen.sh
 user@pc:~$ make
 user@pc:~$ sudo make install
~~~~~~

In case you do not have sudoer privileges, it is possible to install the tool locally by specifying a different installation directory when running the script 'configure':

~~~~~~
 user@pc:~$ ./configure --prefix=LOCALDIR
 user@pc:~$ make
 user@pc:~$ make install
~~~~~~

where LOCALDIR can be any directory where you have writing permission, such as ~/local.

Some more tools are included in the bitextor package and will be installed together with bitextor:

* **hunalign**: a software for sentence alignment (<http://mokk.bme.hu/resources/hunalign/>)
* **mgiza**: machine translation package, here used for building probabilistic bilingual dictionaries (<https://github.com/moses-smt/mgiza>)
* **clustercat**: Fast Word Clustering program, parallelised alternative to mkcls (<https://github.com/jonsafari/clustercat>)
* **apache tika**: a tool for HTML files normalization (<http://tika.apache.org/>)
* **boilerpipe**: a tool for cleaning HTML files to remove useless information such as menus, banners, etc. (<https://code.google.com/p/boilerpipe/>)



### Running Bitextor

There are three ways to call bitextor. Two of them include the first step (downloading the websites) and are:

~~~~~~
  bitextor [OPTIONS] -v LEXICON -u  URL LANG1 LANG2
  bitextor [OPTIONS] -v LEXICON -U FILE LANG1 LANG2
~~~~~~

In the first case, bitextor downloads the URL specified. In the second case, the file specified with the option -U should be a tab-sepparated file containing, in each line, a URL to be crawled and its destination ETT file. In all cases, it is mandatory to specify the lexicon to be used and the target languages to be crawled. One more way to run bitextor is available, using option *-e* to specify an ETT file containing a previously crawled website (this step starts in the second step described in the previous section): 

~~~~~~
  bitextor [OPTIONS] -v LEXICON -e ETT LANG1 LANG2
~~~~~~

Options -u and -e can be combined to specify the file where the documents downloaded from the URL will be stored for future processing.

Several options can be set using the command line options:

* **-U** ***FILE***   sets the path to a file containing a list of URLs and their destination ETT file to be crawled and processed (one per line).
* **-e** ***FILE***   sets the path to the ETT file containing the documents crawled from a website.
* **-L** ***DIRECTORY***   Target path where the log files of each module will be stored (by default, they are stored in a temporal directory which is removed at  the end of the run)
* **-I** ***DIRECTORY***   Target  path  where  the  intermediate  files  of  each module will be stored (by default, they are stored in a temporal directory which is removed at the end of the run)
* **-b** ***NUM***    when this option is enabled, only the first NUM candidates from the RINDEX candidate list are taken into account when computing the bidirectional document alignment.
* **-v** ***FILE***   path to the dictionary used by the script bitextor-lettr2idx.
* **-m** ***NUM***    if the number of wrong alignments in a pair of documents processed by bitextor-align-segments is higher than NUM, the pair of documents is discarded (5 by default).
* **-q** ***NUM***    if the confidence score for a pair of segments aligned by hunalign in bitextor-align-segments is lower than NUM it is discarded (0 by default).
* **-T** ***DIRECTORY***     alternative tmp directory (/tmp by default)
* **-O** ***FILE***     target file containing the result of the crawling (either plain text or a TMX translation memory)
* **-x**        if this option is enabled, the output of bitextor will be formatted as a standard TMX translation memory (this option adds at the end of the pipeline the script bitextor-buildTMX).
* **-a**        if this option is enabled, bitextor will print aligned documents instead of aligned segments; the output is tab-separatted, with the paths to the two aligned files and a general score provided by hunalign to the document en each line.
* **-M**      morphological analyser in the Apertium platform for source language that will allow to apply word matching directly on lemmas; this is an important tool for aglutinant languages in order to obtain a good coverage with the bilingual lexicon approach.
* **-N**      morphological analyser in the Apertium platform for target language that will allow to apply word matching directly on lemmas; this is an important tool for aglutinant languages in order to obtain a good coverage with the bilingual lexicon approach.
* **-O** ***FILE***      if this option is enabled, the output of bitextor will be redirected to file FILE, if not it is redirected to the standard output.
* **-d** ***THRESHOLD***     threshold for the parallel-document confidence score. This threshold can take real values in [0,1], being 0 equivalent to not setting any threshold and 1 the highest threshold possible.
* **-s** ***SIZE***     size limit for the crawling process; if this option is set, the crawling process will stop after the amount of data specified has been crawled. This option must be an amount of Kilobytes (K), Megabytes (M) or Gigabytes (G) for example: '50M' for 50 Megabytes.
* **-t** ***TIME***     time limit for the crawling process; if this option is set, the crawling process will stop after the amount of time specified. This option must be an amount of time and a time unit (h for hours, m for minutes and s for seconds), for example: '35m' for 35 minutes.

More options using **-h** command.


It is worth noting that a bilingual lexicon relating the languages of the parallel corpus that will be built is required. Some dictionaries are provided already, but customized dictionaries can easily be built from parallel corpora as explained in the next section.



### Sample of a bitext

A small sample can be generated by crawling, for example, Miquel Esplà-Gomis' website (one of the developers of Bitextor): <http://www.dlsi.ua.es/~mespla>:

~~~~~~
 user@pc:~$ bitextor -u http://www.dlsi.ua.es/~mespla -b 1 -v en-ca.dic -x en ca
~~~~~~

where *en-ca.dic* is an English-Catalan lexicon that can be downloaded from the project website. 

A small [TMX](https://en.wikipedia.org/wiki/Translation_Memory_eXchange) translation memory can be generated:



~~~~~~
<?xml version="1.0"?>
<tmx version="1.4">
 <header
   adminlang="ca"
   srclang="en"
   o-tmf="PlainText"
   creationtool="bitextor"
   creationtoolversion="4.0"
   datatype="PlainText"
   segtype="sentence"
   creationdate="20140817T174918"
   o-encoding="utf-8">
 </header>
 <body>
   <tu tuid="1" datatype="Text">
    <tuv xml:lang="en">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/software.html</prop>
     <seg>Associació Europea per a la Traducció Automàtica</seg>
    </tuv>
    <tuv xml:lang="ca">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/programari.html</prop>
     <seg>Associació Europea per a la Traducció Automàtica</seg>
    </tuv>
   </tu>
   <tu tuid="2" datatype="Text">
    <tuv xml:lang="en">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/software.html</prop>
     <seg>Software</seg>
    </tuv>
    <tuv xml:lang="ca">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/programari.html</prop>
     <seg>Programari</seg>
    </tuv>
   </tu>
   <tu tuid="3" datatype="Text">
    <tuv xml:lang="en">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/software.html</prop>
     <seg>Gamblr-CAT: Software for word-level quality estimation in computer aided translation based on translation memories.</seg>
    </tuv>
    <tuv xml:lang="ca">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/programari.html</prop>
     <seg>Gamblr-CAT: Programa per a l&apos;estimació de la qualitat per a eines de traucció assistida per ordinador basada en memòries de traducció.</seg>
    </tuv>
   </tu>
   <tu tuid="4" datatype="Text">
    <tuv xml:lang="en">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/software.html</prop>
     <seg>This software allows to obtain binary quality estimations at the level of words (also called word-keeping recommendations) for translation suggestions produced by a translation memory tool by using either statistical word alignments or external sources of bilingual information.</seg>
    </tuv>
    <tuv xml:lang="ca">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/programari.html</prop>
     <seg>Aquest programa permet obtenir estimacions de la qualitat binàries a nivell de paraula per a suggeriments de traducció proporcionats per memòries de traducció fent servir alineaments de paraules o fonts d&apos;informació bilingüe extenres.</seg>
    </tuv>
   </tu>
   <tu tuid="5" datatype="Text">
    <tuv xml:lang="en">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/software.html</prop>
     <seg>Gamblr-MT: Software for word-level quality estimation in machine translation.</seg>
    </tuv>
    <tuv xml:lang="ca">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/programari.html</prop>
     <seg>Gamblr-MT: Programa per a l&apos;estimació de la qualitat per a traducció automàtica.</seg>
    </tuv>
   </tu>
   <tu tuid="6" datatype="Text">
    <tuv xml:lang="en">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/software.html</prop>
     <seg>This is a collection of scripts that allow to obtain a collection of features for word-level quality estimation using external sources of bilingual information.</seg>
    </tuv>
    <tuv xml:lang="ca">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/programari.html</prop>
     <seg>Es tracta d&apos;una col·lecció de scripts que permet obtenir uan col·lecció de característiques per a l&apos;estimació de la qualitat de la traducció fent servir fonts d&apos;informació bilingüe externes.</seg>
    </tuv>
   </tu>
   <tu tuid="7" datatype="Text">
    <tuv xml:lang="en">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/software.html</prop>
     <seg>Bitextor: Software for building parallel data from multilingual websites.</seg>
    </tuv>
    <tuv xml:lang="ca">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/programari.html</prop>
     <seg>Bitextor: Programari per a la creació de corpus paral·lels a partir de llocs web multilíngües.</seg>
    </tuv>
   </tu>
   <tu tuid="8" datatype="Text">
    <tuv xml:lang="en">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/software.html</prop>
     <seg>This tool is able to create a parallel corpus from a multilingual website by using only a bilingual lexicon.</seg>
    </tuv>
    <tuv xml:lang="ca">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/programari.html</prop>
     <seg>Aquesta eina pot crear un corpus paral·lel a partir d&apos;un lloc multilíngüe fent servir només un lexicó bilingüe.</seg>
    </tuv>
   </tu>
   <tu tuid="9" datatype="Text">
    <tuv xml:lang="en">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/software.html</prop>
     <seg>OmegaT-SessionLog: Plugin for tracking the actions of a translator when using the computer aided translation based on translation memories tool OmegaT. This plugin creates an XML session log containing all the actions taken by the translation using this tool.</seg>
    </tuv>
    <tuv xml:lang="ca">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/programari.html</prop>
     <seg>OmegaT-SessionLog: Complement per a enregistrar les accions que un traductor professional duu a terme quan fa servir l&apos;eina de traducció assistida per ordinador basada en memòries de traducció OmegaT. Aquest complement crea un registre de la sessió en XML que conté totes les accions realitzades pel traductor durant el procés de traducció.</seg>
    </tuv>
   </tu>
   <tu tuid="10" datatype="Text">
    <tuv xml:lang="en">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/software.html</prop>
     <seg>OmegaT-Marker-Plugin: Plugin for OmegaT that implements the heuristic word-level quality estimation system.</seg>
    </tuv>
    <tuv xml:lang="ca">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/programari.html</prop>
     <seg>OmegaT-Marker-Plugin: Complement per a l&apos;eina de traducció assistida per ordinador basada en memòries de traducció OmegaT que implementa un mètode heurístic per a l&apos;estimació de la qualitat a nivell de paraules.</seg>
    </tuv>
   </tu>
   <tu tuid="11" datatype="Text">
    <tuv xml:lang="en">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/software.html</prop>
     <seg>This plguin allows to apply some of the methods implemented in Gamblr-CAT for word-level quality estimation in translation memories.</seg>
    </tuv>
    <tuv xml:lang="ca">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/programari.html</prop>
     <seg>Aquest complement permet aplicar alguns dels mètodes implementats en Gamblr-CAT per a l&apos;estimació de la qualitat de la traducció en memòries de traducció.</seg>
    </tuv>
   </tu>
   <tu tuid="12" datatype="Text">
    <tuv xml:lang="en">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/software.html</prop>
     <seg>Flyligner: Word-alignment software based on external sources of bilingual information.</seg>
    </tuv>
    <tuv xml:lang="ca">
     <prop type="source-document">http://www.dlsi.ua.es/~mespla/programari.html</prop>
     <seg>Flyligner: Eina per a l&apos;alineament de paraules basada en fonts d&apos;informació bilingüe externes.</seg>
    </tuv>
   </tu>
 </body>
</tmx>
~~~~~~
If you want to store the translation memory in a file, use the option **-O**.