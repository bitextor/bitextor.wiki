Bitextor 6 is implemented as a Unix pipeline, which means that every module outputs a text output that is taken by the next module from the standard input. This makes Bitextor modular and easy to parallelize, as all the modules will be running at the same time. This page describes the most relevant formats produced by some of the modules of the tool.

## ETT
Encoded and Typed Text files (ETT) is one of the most basic intermediate files used in Bitextor. This is a tab-separated format, where each line corresponds to a file crawled from the Internet. Each line contains the following fields:

`original_encoding	mimetype	url	content(base_64)`

* *original_encoding*: the character encoding of the file before it was converted to UTF-8
* *mimetype*: mime type of the file crawled
* *url*: original URL from which the file was downloaded
* `content(base_64)`: the content of the whole file crawled, converted to UTF-8 and encoded in [base64](https://en.wikipedia.org/wiki/Base64)

## LETT
Language-detected, Encoded and Typed Text files (LETT). This format is an extension of the ETT format mentioned above that adds an additional field at the beginning of each line with document level language detection:

`language-ISO-639-1	original_encoding	mimetype	url	content(base_64)`

* *language-ISO-639-1*: The two-character language code as defined by the ISO 639-1

## LETTR
Language-detected, Encoded and Typed Text with structure Representation files (LETTR). This format is an extension of the LETT format mentioned above that adds an additional field at the end of each line with HTML/XML document structure representation:

`language-ISO-639-1	original_encoding	mimetype	url	content(base_64)	structure_representation`

This *structure_representation* is a string that acts as a simplified representation of the whole document, therefore allowing the comparison between documents through string distances such as [edit distance](https://en.wikipedia.org/wiki/Edit_distance). To build such representations, an UTF-8 character is assigned to each XML/HTML tag; in addition, each fragment of plain text is replaced with the underline character '_' (namely, given a sequence of plain text *t*, it is replaced by a number of underline characters equivalent to `log(|*t*|)`. For example, for the fragment of XML:

```
<body>
  <h1>Bitextor pipeline</h1>
  <p>Bitextor is a tool for automatically harvesting bitexts from multilingual websites. It is free/open-source software distributed under GLP v3 license.</p>
</body>
```
the resulting representation is `ab_cd__ef`, where `a`, `b`, `c`, `d`, `e`, and `f` correspond to labels `<body>`, `<h1>`, `</h1>`, `<p>`, `</p>`, and `</body>`. The text in the heading (`h1`) has character-length 18, which corresponds to a single '_' character (`log(18)=1.255`) and the one in the paragraph (`p`) has length 150, which corresponds to two '__' characters (`log(18)=2.176`).

## IDX
IDX documents are tab-separated files contain an index of words per language and the IDs of the documents where they were found. Each line of an IDX file represents a word and consists of the following fields:

`lang_code    word      doc_idx[,doc_idx,doc_idx,...]`

* *lang_code*: two-character language code of the language.
* *word*: indexed word
* *doc_idx*: index of the document where the word was found. *doc_idx* is the line number of the corresponding document in an LETT file. As a way of reducing the size of the files, after the first *doc_idx*, any subsequent *doc_idx* is computed as the difference of the actual document index and the previous one. In order to implement this strategy it is necessary to first sort the list of document indexes.

## RIDX
RIDX documents are tab-separated files that contain, for each document in language *LANG1*, which are the most promising candidates to be parallel in *LANG2*. Each line in in a RIDX corresponds to a file in *LANG1* and contains the following fields:

`doc_idx      doc_idx:score1[:score2:score3...]     [doc_idx:score[:score2:score3...]     doc_idx:score[:score2:score3...]     ...]`

* *doc_idx*: index of the document where the word was found. *doc_idx* is the line number of the corresponding document in an LETT file.
* *score*: score assigned to the parallel document candidate. A given pair of documents can have several scores assigned to it.

## DOCALG
The DOCALG files are the result of aligning a collection of documents from a website. A tab-separated format is again used, where each line corresponds to a pair of aligned documents. Each line contains the following fields:

`url1	url2	clean_text1_in_base64	clean_text2_in_base64`

* *url1* and *url2*: URL from where the pair of files aligned was obtained.
* *clean_text1_in_base64* and *clean_text2_in_base64*: the content of the two aligned files, converted to UTF-8 and encoded in [base64](https://en.wikipedia.org/wiki/Base64).