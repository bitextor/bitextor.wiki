## Necessary resources
Bitextor could be used for any language pair as long as all the necessary resources are provided. These resources are the following:
* Word tokenizer: we mainly use [Moses](https://github.com/moses-smt/mosesdecoder/blob/master/scripts/tokenizer/tokenizer.perl) tokenizer
* Sentence splitter: there are several available options, such as [Moses](https://github.com/moses-smt/mosesdecoder/blob/master/scripts/ems/support/split-sentences.perl) or [NLTK](https://www.nltk.org/_modules/nltk/tokenize.html#sent_tokenize)

In any case, both these scripts must read from standard input and write to standard output.

Depending on the document alignment approach one of the following is necesarry: 
* For MT-based document alignment, MT system command that reads source language text from standard input and writes translated text to standard output
* For dictionary-based document alignment (as well as hunalign sentence alignment), bilingual lexica (dictionary). It is possible to provide one, or generate a dictionary using a parallel corpus. Some dictionaries (mainly for European language pairs) can be found [here](https://github.com/bitextor/bitextor-data/releases/tag/bitextor-v1.0).

Optionally, you can provide a Bicleaner model, or a parallel corpus to train one. A number of pre-trained models can be found [here](https://github.com/bitextor/bitextor-data/releases/tag/bicleaner-v1.1).

## Russian-English example
This guide will focus on using Bitextor for Russian-English language pair, using dictionary based document alignment and hunalign for sentence alignment. 
