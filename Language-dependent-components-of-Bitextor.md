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
Two different tools can be used to identify the language of the texts crawled by Bitextor: langid.py, the default library in Bitextor, and cld3, the library used in the alternative pre-processing module by using option (--jhu-lett).

Last version of langid.py covers 97 languages:
```
af, am, an, ar, as, az, be, bg, bn, br, bs, ca, cs, cy, da, de, dz, el, en,
eo, es, et, eu, fa, fi, fo, fr, ga, gl, gu, he, hi, hr, ht, hu, hy, id, is,
it, ja, jv, ka, kk, km, kn, ko, ku, ky, la, lb, lo, lt, lv, mg, mk, ml, mn,
mr, ms, mt, nb, ne, nl, nn, no, oc, or, pa, pl, ps, pt, qu, ro, ru, rw, se,
si, sk, sl, sq, sr, sv, sw, ta, te, th, tl, tr, ug, uk, ur, vi, vo, wa, xh,
zh, zu
```
cld3 supports:
```
eo, co, eu, ta, de, mt, ps, te, su, uz, zh-Latn, ne, nl, sw, sq, hmn, ja, no,
mn, so, ko, kk, sl, ig, mr, th, zu, ml, hr, bs, lo, sd, cy, hy, uk, pt, lv,
iw, cs, vi, jv, be, km, mk, tr, fy, am, zh, da, sv, fi, ht, af, la, id, fil,
sm, ca, el, ka, sr, it, sk, ru, ru-Latn, bg, ny, fa, haw, gl, et, ms, gd,
bg-Latn, ha, is, ur, mi, hi, bn, hi-Latn, fr, yi, hu, xh, my, tg, ro, ar, lb,
el-Latn, st, ceb, kn, az, si, ky, mg, en, gu, es, pl, ja-Latn, ga, lt, sn, yo,
pa, ku
```
If you are planning to work with a language that is not covered by these tools, you can either try to train a for langid.py: https://github.com/saffsd/langid.py#training-a-model

If you have your own language-detection library, you can try to replace langid.py on the script where it is used: bitextor-ett2lett

# Tokenization and sentence splitting

# Sentence alignment

