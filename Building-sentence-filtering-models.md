Bitextor suports two different tools for sentence-aligned parallel corpus filtering: bicleaner and zipporah, that can be enabled by adding options `--bicleaner <CONFIG_FILE>` or `--zipporah <MODEL>`, resepctively.

Option `--bicleaner` expects the path to the YAML configuration file of the bicleaner model trained for the specific languages (see [bicleaner documentation](https://github.com/bitextor/bicleaner/blob/master/README.md)). Bicleaner provides a comperhensive that describes how to train models for new language pairs.

Option `--zipporah` expects the path to a directory containing all the files required to run zipporah. For languages LANG1 and LANG2, these files are:
* `dict.LANG1-LANG2` and `dict.LANG2-LANG1`
* `lm.LANG1` and `lm.LANG2`
* `truecase-model.LANG1` and `truecase-model.LANG2`
* `vocab.LANG1` and `vocab.LANG2`
* `model.LANG2`

In order to train a zipporah model for a new language pair, it is necessary to download and compile:
* mosesdecoder: [https://github.com/moses-smt/mosesdecoder](https://github.com/moses-smt/mosesdecoder)
* fast_align: [https://github.com/clab/fast_align](https://github.com/clab/fast_align)

Then, the code avilable at the [zipporah repository](https://github.com/hainan-xv/zipporah) can be used to build most of the elements of the model. To do so, it is necessary to have a correctly aligned parallel corpus (good data), a noisy aligned parallel corpus (bad data), and a development set (parallel data) for the language pair desired, as described by its authors in the paper [Zipporah: a Fast and Scalable Data Cleaning System for Noisy Web-Crawled Parallel Corpora](https://www.cs.jhu.edu/~hxu/zipporah.pdf), by Hainan Xu and Philipp Koehn. Then, the zipporah step-by-step training can be run on this data as follows:
`bash run.sh CONFIGFILE`
where `CONFIGFILE` is a configuration file similar to the [sample one](https://github.com/hainan-xv/zipporah/blob/master/configs/test) provided in the same repository. After this, four directories will be created inside the working directory: step-1, step-2, step-3, and step-4. The required files can be found in:
* `step-1/model` contains `lm.LANG1`, `lm.LANG2`, `dict.LANG1-LANG2` and `dict.LANG2-LANG1`
* `step-1/model/ngram/` contains `vocab.LANG1` and `vocab.LANG2`
* `step-4/logistic/` contains `model` (which needs to be renamed as `model.LANG2`)

The only files that are not build by zipporah itself are the truecasing models, that need to be trained by using the [mosesdecoder toolkit](http://www.statmt.org/moses/?n=moses.baseline).