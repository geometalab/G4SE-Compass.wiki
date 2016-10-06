# Search syntax for G4SE search API
## Modes that can be combined any amount of time in one search query
* AND: This is the default behavior, and whitespace
corresponds to an AND. Searches for occurrences of all words in the search query.
`digital AND orthophoto` (same as `digital AND orthophoto`)
* OR: searches for meta data records matching both search words
`digital OR orthophoto`
* NOT: excludes this term from the search results. NOTE: It cannot stand alone!
`digital AND NOT orthophote`
* "": Searches metadata records containing the exact string.
`"Pfäffikon ZH"`