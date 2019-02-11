# Welcome!
## Bitextor quick guide
### What is Bitextor?

Bitextor is a free/open-source tool for automatically harvesting bitexts from the Internet. This wiki is written for latest released version (**Bitextor 6.X**). 

For help regarding `master` branch code (future release) or any other development branch, see README.md.

It is a highly modular tool, consisting of a collection of scripts, that works by downloading an entire website (applying a filter to download only those files written in HTML/XML) and comparing every pair of files. It uses a bilingual lexicon for preliminary detecting candidate pairs of documents. Then, a filter based on several features of the documents downloaded is applied for producing the collection of aligned documents. Finally, the documents are aligned at the level of segments.

The objective of this application is to provide a simple way to obtain bilingual corpora in a semi-supervised way to train machine translation systems or to obtain translation memories to support computer-aided translation.


### Who develops Bitextor?

Bitextor is a project of the Department of Software and Computing Systems (University of Alacant) and the company [Prompsit Language Engeneering](http://www.prompsit.com/). The initial version (1.0,  2006-05-02) was developed by Enrique Sánchez Villamil. The tool has been re-implemented and redesigned along the time, and the current version has been developed and is maintained by:

* Leopoldo Pla Sempere <lpla@dlsi.ua.es>,
* Sergio Ortiz Rojas <sergio@prompsit.com>,
* Miquel Esplà Gomis <mespla@dlsi.ua.es>, and
* Mikel L. Forcada <mlf@dlsi.ua.es>.


### Downloads

Bitextor can be downloaded from the [Bitextor Github web page](https://github.com/bitextor/bitextor). The code is available under [General Public License v3](http://www.gnu.org/copyleft/gpl.html) at the [GIT server of the project](https://github.com/bitextor/bitextor.git).

Pre 6.0 releases are still located at https://sourceforge.net/projects/bitextor/files/

### Requirements

Basically, just run these commands in a Ubuntu/Debian environment to install Bitextor default modules dependences:

~~~~~~
git submodule update --init --recursive
sudo apt install cmake g++ automake pkg-config openjdk-8-jdk python3 python3-pip python3-magic libboost-all-dev maven
sudo pip3 install python-Levenshtein tensorflow keras iso-639 langid nltk regex h5py
#If you don't want to be bleeding edge with pip
sudo pip3 install -r requirements.txt
#If you are using Ubuntu 14.04 install tensorflow 1.4.1:
sudo pip3 install tensorflow==1.4.1
~~~~~~

[More information about dependences](https://github.com/bitextor/bitextor#dependences)

### Installing Bitextor

To install bitextor from a released and packaged code, you will first need to run the script `autogen.sh`, which will identify the location of the external tools used. Then the code will be compiled and installed by means of the command 'make':

~~~~~~
 user@pc:~$ ./autogen.sh
 user@pc:~$ make
 user@pc:~$ sudo make install
~~~~~~


In case you do not have sudoer privileges, it is possible to install the tool locally by specifying a different installation directory when running the script `autogen.sh`:

~~~~~~
 user@pc:~$ ./autogen.sh --prefix=LOCALDIR
 user@pc:~$ make
 user@pc:~$ make install
~~~~~~

where LOCALDIR can be any directory where you have writing permission, such as ~/local.


### Running Bitextor

There are many ways to call `bitextor`, but here we explain the three most used ones. Two of them include the first step (downloading the websites) and are:

~~~~~~
  bitextor [OPTIONS] -v LEXICON -u  URL LANG1 LANG2
  bitextor [OPTIONS] -v LEXICON -U FILE LANG1 LANG2
~~~~~~

In the first case, bitextor downloads the URL specified. In the second case, the file specified with the option -U should be a tab-sepparated file containing, in each line, a URL to be crawled and its destination ETT file. In all cases, it is mandatory to specify the lexicon to be used and the target languages to be crawled. One more way to run bitextor is available, using option *-e* to specify an ETT file containing a previously crawled website (this step starts in the second step described in the previous section): 

~~~~~~
  bitextor [OPTIONS] -v LEXICON -e ETT LANG1 LANG2
~~~~~~

Options -u and -e can be combined to specify the file where the documents downloaded from the URL will be stored for future processing.

Several entry and exit points, alternative modules and debug or log options can be set using the command line options:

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

More available by using **-h** command. Options can be provided either when calling bitextor or by definning them in a configuration file as in the following example:
```
bitextor --config-file CONFIGFILE -u URL LANG1 LANG2
```
A sample configuration file (`baseline.conf`) can be found in this repository. This sample configuration file assumes that the path to the bilingual lexicons is in `bitextor-dictionaries` relative path folder from your running path. Change it if it is necessary.

Some dictionaries are provided in [bitextor-data](https://github.com/bitextor/bitextor-data) repository, but customized dictionaries can easily be built from parallel corpora as explained in the next section. It is also possible to use other lexicons already available, such as those in [OPUS](http://opus.nlpl.eu/), as long as their format is compatible with the one defined [here](https://github.com/bitextor/bitextor/wiki/Build-bilingual-lexicons-from-parallel-corpora).



More advanced explanations of commands in [README.md](https://github.com/bitextor/bitextor/blob/master/README.md). Also, here we have a [sample of a running bitext](https://github.com/bitextor/bitextor/wiki/Sample-of-a-bitext) to check the installation.