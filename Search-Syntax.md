# Search syntax for G4SE search API
## Modes that can be combined any amount of time in one search query
* `AND`: This is the default behavior, and whitespace
corresponds to an AND. Searches for occurrences of all words in the search query.
`digital AND orthophoto` (same as `digital orthophoto`)
* OR: searches for meta data records matching both search words
`digital OR orthophoto`
* NOT: excludes this term from the search results. NOTE: It cannot stand alone!
`digital NOT orthophoto` (same as `digital AND NOT orthophoto`)
* "": When you put a word or phrase in quotes, the results will only include pages with the same words in the same order as the ones inside the quotes. Only use this if you're looking for an exact word or phrase, otherwise you'll exclude many helpful results by mistake.
`"Pfäffikon ZH"`
* `*`: arbitrary characters following/leading, ie. `tr*` will search for `tree`, `track`, etc.
* `?`: arbitrary character inside/at the end, ie. `tra??` will search for `train`, `track`
* `^`: boosting a search term, ie. `switzerland OR zurich^5` boosts the term `zurich` five times higher than switzerland, so entries containing zurich will be listed higher
* `~`: Fuzzy search, ie. `swaus~` will search for permutation with distance two, so `swiss` will be found. Typing `sxwitzeeland~` will still be able to find `Switzerland`. Be aware that the longer the word, the slower the search for all possible permutations will be, so use carefully.