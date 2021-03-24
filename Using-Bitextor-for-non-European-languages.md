# Bitextor with non-European languages

## Necessary resources

Bitextor could be used for any language pair as long as all the necessary resources are provided. These resources are the following:

* Word tokenizer: we mainly use [Moses](https://github.com/moses-smt/mosesdecoder/blob/master/scripts/tokenizer/tokenizer.perl) tokenizer
* Sentence splitter: there are several available options, such as [Moses](https://github.com/moses-smt/mosesdecoder/blob/master/scripts/ems/support/split-sentences.perl) or [NLTK](https://www.nltk.org/_modules/nltk/tokenize.html#sent_tokenize)
* Lemmatizer/stemmer (optional): for example, Apertium's morphological analyser [lttoolbox](http://wiki.apertium.org/wiki/Lttoolbox)

In any case, these scripts must read from standard input and write to standard output.

Depending on the document alignment approach one of the following is necessary:

* For MT-based document alignment, MT system command that reads source language text from standard input and writes translated text to standard output
* For dictionary-based document alignment (as well as hunalign sentence alignment), bilingual lexica (dictionary). It is possible to provide one, or generate a dictionary using a parallel corpus. Some dictionaries (mainly for European language pairs) can be found [here](https://github.com/bitextor/bitextor-data/releases/tag/bitextor-v1.0).

Optionally, you can provide a Bicleaner model, or a parallel corpus to train one. A number of pre-trained models can be found [here](https://github.com/bitextor/bicleaner-data/releases/latest).

## English-Russian example

This guide will focus on using Bitextor for English-Russian language pair, using dictionary based document alignment and hunalign for sentence alignment.

### Tokenizer and sentence splitting

In this example, we will use Moses for tokenization and sentence splitting, since it has support for both Russian and English. The tokenizer is included in the Bitextor repository, so it can be used like this in the config file:

```yaml
wordTokenizers: { 'en' : "~/bitextor/preprocess/moses/tokenizer/tokenizer.perl -q -b -a -l en", 'ru' : "~/bitextor/preprocess/moses/tokenizer/tokenizer.perl -q -b -a -l ru" }
sentenceSplitters: { 'en' : "~/bitextor/preprocess/moses/ems/support/split-sentences.perl -q -b -l en", 'ru' : "~/bitextor/preprocess/moses/ems/support/split-sentences.perl -q -b -l ru" }
```

Furthermore, if you want to include a morphological analyser as well you can check out [this guide](https://github.com/bitextor/bitextor/wiki/Using-Apertium-morphological-analyser).

### Building dictionary

To build a biligual lexicon it is necessary to provide a parallel corpus. The format of the parallel corpus should be two separate files (one for lang1 and the other for lang2), that contain parallel sentences in each line.

```plain
corpus.lang1        corpus.lang2
sentence1_lang1        sentence1_lang2
sentence2_lang1        sentence2_lang2
...                    ...
```

**Suggestion**: [OPUS](http://opus.nlpl.eu/) is a good resource for finding parallel data for different language pairs.

The config file should specify the path where the dictionary will be generated, as well as one or multiple corpus prefixes. For each prefix Bitextor expects two files: `prefix.lang1.xz` and `prefix.lang2.xz`. So, for the example below it should be `~/QED.en-ru.en.xz` and `~/QED.en-ru.ru.xz`.

```yaml
documentAligner: DIC
dic: ~/permanent/en-ru.dic # path where the generated dictionary will be stored
initCorpusTrainPrefix: ["~/QED.en-ru"] # one or more corpus prefixes
```

### Training Bicleaner model

As mentioned above, to use Bicleaner for parallel data filtering, you must either provide a pre-trained model or train a new one. The process of training a new model is similar to the previous step.

Again, you must provide a parallel corpus (same format as before) and specify the corresponding prefixes in the `bicleanerCorpusTrainingPrefix` parameter. It is important to note that when training a Bicleaner model, `initCorpusTrainPrefix` is also mandatory, since Bicleaner needs to build a statistial dicrionary to train a model. Furthermore, it is important to provide two different corpora as this helps Bicleaner deal with unknown words during scoring.

```yaml
bicleaner: ~/bicleaner-model/en-ru/training.en-ru.yaml # path where the trained model will be stored
bicleanerThreshold: 0.6 # optional (default 0.0)
bicleanerCorpusTrainingPrefix: ["~/Tanzil.en-ru"] # one or more corpus prefixes
initCorpusTrainPrefix: ["~/QED.en-ru"] # one or more corpus prefixes
```
