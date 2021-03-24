# Building a bilingual lexicon from parallel corpora

To create a parallel corpus, it is necessary to have a bilingual dictionary containing translations of words. These dictionaries are formatted as follows:

~~~~~~plain
LANGUAGE1_CODE    LANGUAGE2_CODE
word1_in_language1     word1_in_language2
word2_in_language1       word2_in_language2
word3_in_language1       word3_in_language2
...    ...
~~~~~~

For example, a valid dictionary could be:

~~~~~~plain
en    es
car coche
and y
letter  carta
... ...
~~~~~~

Some dictionaries are available in <https://github.com/bitextor/bitextor-data/releases/tag/bitextor-v1.0>. However, customised dictionaries can be automatically built from parallel corpora. `bitextor` can create automatically those dictionaries if you provide `initCorpusTrainPrefix` option.

If you still want to manually create them, `bitextor` includes the script `bitextor-builddics` to ease the creation of these dictionaries. The script uses the tool [MGIZA](https://github.com/moses-smt/mgiza) and [clustercat](https://github.com/jonsafari/clustercat) to build probabilistic dictionaries, which are filtered to keep only those pairs of words fitting the following two criteria:

- both words must occur at least  10 times in the corpus; and
- the harmonic mean of translating the word from lang1 to lang2 and from lang2 to lang1 must be equal or higher than 0.2.

To obtain a dictionary, it is only needed to have a parallel corpus in the following format:

- the corpus must be composed by two files, one containing the segments in lang1, and the other containing the segments in lang2; and
- the segments appearing in the same line in both files must be parallel.
For a pair of files FILE1 and FILE2 containing a parallel corpus, the script would be used as follows:

~~~~~~bash
user@pc:~$ ./bitextor-builddics LANG1 LANG2 FILE1 FILE2 OUTPUT
~~~~~~

with OUTPUT being the path to the file which will contain the resulting dictionary.
