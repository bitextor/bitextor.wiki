## INTRODUCTION

Bitextor is a tool for automatically harvesting bitexts from multilingual websites. The user must provide a URL, a list of URLs in a file (one per line), or the path to a directory containing a crawled website. It is also necessary to specify the two languages on which the user is interested by setting the language IDs following the [ISO 639-1](http://en.wikipedia.org/wiki/ISO_639-1). The tool works following a sequence of steps:

1. Downloads a website by using Creepy adapted code : see module [bitextor-crawl](bitextor-crawl) (optional step);
2. The files in the website are deduped, type and encoding analysed (deleting non-HTMLs), cleaned and standardised creating ETT files (Encoded and Typed Text): see module [bitextor-crawl2ett](bitextor-crawl2ett);
3. The language of every web page is detected using LangID (the 'l' at 'lett'): see module [bitextor-ett2lett](bitextor-ett2lett);
4. The HTML structure is analysed to create a representation which is used to compare the different web pages (A.K.A. raspa, the 'r' at 'lettr'): see module [bitextor-lett2lettr](bitextor-lett2lettr);
5. A preliminary list of document-alignment candidates is obtained by computing bag-of-word-overlapping measures: see modules [bitextor-lett2idx](bitextor-lett2idx) and [bitextor-idx2ridx](bitextor-idx2ridx);
6. The candidates are checked by using the HTML structure (raspa): see module [bitextor-distancefilter](bitextor-distancefilter);
7. The documents are aligned: see module [bitextor-align-documents](bitextor-align-documents);
8. A set of aligned documents is obtained from the aligned documents using Hunalign: see modules [bitextor-align-segments](bitextor-align-segments) and [bitextor-cleantextalign](bitextor-cleantextalign);
9. The aligned segments are formatted into TMX standard format: see module [bitextor-buildTMX](bitextor-buildTMX) (optional step).

It is worth noting that Each of these steps can be run separately.