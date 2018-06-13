Bitextor and its components have been designed to be as much language independent as possible. However, some of the components and techniques implemented use models or resources that are specific for the target language pair aimed by the user. This page briefly list these language-dependent elements in the pipeline in order to ease the task of adapting Bitextor to be used with a new language pair.

# Document alignment

A language-dependent resource is required for document-alignment, which may be a machine translation system if the Paracrawl document aligner is used, or a bilingual lexicon if the native document aligner of Bitextor is used.

## Paracrawl document aligner
For the two languages on which crawling is carried out (LANG1 and LANG2), the approach adopted for the [Paracrawl document aligner](https://github.com/paracrawl/document-aligner) requires to translate all the documents in LANG2 into LANG1 and the apply a monolingual similarity search. Therefore, this method requires to provide a script that carries out machine translation. This script should read text in  LANG2 from the standard input, and output its translation in LANG1 through the standard output. The machine translation technique can be chosen by the user as this script is used as a black box by the system.

## Bitextor native document aligner
In the case of Bitextor, the approach taken consists in using a bilingual lexicon to compute bag-of-words overlapping metrics of similarity between documents in LANG1 and LANG2. These lexicons must be a tab-separated list of fields, with the two-character code of the languages in the first line and a pair of (parallel) words per line for the rest of the document:
~~~~~~
LANGUAGE1_CODE	LANGUAGE2_CODE
word1_in_language1	word1_in_language2
word2_in_language1       word2_in_language2
word3_in_language1       word3_in_language2
...	...
~~~~~~

# Language identification

# Tokenization and sentence splitting

# Sentence alignment