Bitextor is implemented as a Unix pipeline, which means that every module outputs a text output that is taken by the next module from the standard input. This makes Bitextor modular and easy to parallelize, as all the modules will be running at the same time. This page describes the most relevant formats produced by some of the modules of the tool.

## ETT
Encoded and Typed Text files (ETT) are tab separated files designed by Bitextor team to exchange text files as HTML or XML in a compact way. Files must follow these guidelines and format:

`original_encoding	mimetype	url	content(base_64)`

* The `original_encoding` is the one that tha document had when crawled/created.
* The decoded `content(base_64)` must be in UTF-8

## LETT
Language-detected, Encoded and Typed Text files (LETT) have more infomation than ETT including a first column with document level language detection:

`language-ISO-639-1	original_encoding	mimetype	url	content(base_64)`

* The language code must follow ISO-639-1

## LETTR
LETT content can be processed to obtain a representation of the structure formatted as a string (here called 'raspa'), containing both html tags and the number of words in the text blocks. The resulting file is Language-detected, Encoded and Typed Text and Raspa files (LETTR).

`language-ISO-639-1	original_encoding	mimetype	url	content(base_64)	raspa`

* Useful to compare structures between two HTML files or extract features from them
* Bitextor script that extracts the Raspa is named `bitextor-lett2lettr`


## DOCALG
The DOCALG files are the result of aligning two documents. Format just contains URLs and `plain_content(base_64)` of both documents.

`url1	url2	clean_text1_in_base64	clean_text2_in_base64`

* HTML structure from the content must be removed in this file