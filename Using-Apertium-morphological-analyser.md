# Morphological analyser

**NOTE**: The contents of this article refer to Bitextor version that is currently implemented in `morphanalyser` branch.

Bitextor allows specifying a lemmatizer/stemmer script to use for text tokenization, along with word tokeniser and sentence splitter. It should be a script that reads text from standard input and writes to standard output. This page will showcase the use of [Apertium's morphological analyser](http://wiki.apertium.org/wiki/Lttoolbox) for this purpose.

## Installation

The easiest way to install Apertium is using packaging. For Debian-based system you can use the following commands:

```bash
# Pick one:
# Nightly, unstable, new, almost always use this:
wget https://apertium.projectjj.com/apt/install-nightly.sh -O - | sudo bash
# Release, stable, old:
wget https://apertium.projectjj.com/apt/install-release.sh -O - | sudo bash

# Install dev tools:
sudo apt-get -f install apertium-all-dev
```

More information about installation [here](http://wiki.apertium.org/wiki/Installation) and [here](http://wiki.apertium.org/wiki/Install_Apertium_core_using_packaging).

## Lttoolbox

Lttoolbox is Apertium's tool for morphological analysis. Further information about this tool and its usage can be found [here](http://wiki.apertium.org/wiki/Lttoolbox).

### Compilation

To use lttoolbox for a certain language you must first download and compile the corresponding `.dix` dictionary using `lt-comp`. [This page](https://apertium.github.io/apertium-on-github/source-browser.html) will help you find these resources.

After downloading a dictionary (for example, `apertium-eng.eng.dix`) you can generate a morphological analyser with the following command:

```bash
lt-comp lr apertium-eng.eng.dix eng.bin
```

Further informaction about compilation [here](http://wiki.apertium.org/wiki/Compiling_dictionaries).

### Processing

Once you have the analyser binary, you can use it like this:

```bash
$ echo "cats" | lt-proc eng.bin
^cats/cat<n><pl>$
```

However, it is recommended to pair `lt-proc` with `apertium-destxt` and `apertium-retxt`, because some special characters might apprear in the text that will cause `lt-proc` to give an error. `apertium-destxt` escapes these special characters, and `apertium-retxt` unescapes them after the analysis.

```bash
# without apertium-destxt you will get a std:exception
$ echo "cats @" | apertium-destxt | lt-proc eng.bin | apertium-retxt
```

You can read more about `lttoolbox` usage [here](http://wiki.apertium.org/wiki/Using_an_lttoolbox_dictionary).

Finally, the morphological analyser script that Bitextor expects should not output the formatting that `lttoolbox` uses. Instead, the script you use should directly output the lemmatized form. You can achieve this by using the following command:

```bash
apertium-destxt | lt-proc eng.bin | apertium-retxt | sed 's:\^[^/]\+/\*\?::g' | sed 's:\([⁰¹²³⁴⁵⁶⁷⁸⁹]\)*\(<[^\$]\+\)*\$::g'
```

## Dictionary

If you plan to use dictionary-based approach for document alignment and/or hunalign for segment alignment, keep in mind that the dictionary that you use should contain morphemes for the language(s) that will be lemmatized.
Note that the resources from our [data repository](https://github.com/bitextor/bitextor-data/releases/tag/bitextor-v1.0) do not contain lemmatized version of words.

An easy way to get a lemmatized version of a regular dictionary is to apply your lemmatizer/stemmer to the corresponding column of the dictionary. For example, if you have an English-Finnish dictionary `en-fi.dic` and you want to obtain a new dictionary with the lemmatized version of the finnish side you could do it like this:

```bash
paste <(cat en-fi.dic | cut -f 1) <(cat en-fi.dic | cut -f 2 | fi-lemmatizer.sh) > en-fi-morpheme.dic
```

Note that if you lemmatize both sides, you might want to use `uniq` command since you might end up with repeated lines.

```bash
paste <(cat en-fi.dic | cut -f 1 | en-lemmatizer.sh) <(cat en-fi.dic | cut -f 2 | fi-lemmatizer.sh) | uniq > en-morpheme-fi-morpheme.dic
```

## Configuration file

Finally, to include a lemmatizer in the Bitextor configuration file, variables `LANG1MorphologicalAnalyser` and/or `LANG2MorphologicalAnalyser` should be used.
