# Search syntax for G4SE search API
## Modes that can be combined any amount of time in one search query
* whitespace: searches for occurrences of all words in the search query.
    digital orthophoto
* &: searches for meta data records matching both search words
    digital & orthophoto
* & !: searches for meta data records not matching the word with the exclamation mark in front of it
    digital & !orthophote 
## None combinable modes
* "": Searches metadata records containing the exact string.
    "Pfäffikon ZH"