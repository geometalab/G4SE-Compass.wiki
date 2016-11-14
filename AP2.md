SearchEngine (AP2):

1. Bug: OR search
1. Bug: translation config. issue (roads <-> Strassen)
1. Bug: escape links 
1. Enhancement: Better documentation of search syntax and usage
1. Enhancement: Better ranking (Remark: What are the test queries?)
1. Enhancement: Better user guidance through API response (error message)
1. Enhancement: Replace Service Type "GeoVITE" by a better type (Remark: better type name?)
1. Enhancement: Resultset contains latest only (where available)
1. Issue: Better performance 
1. Issue: Eliminate doublettes in word list
1. Issue: Details page not loading (Remark: Cannot reproduce)

Folgeprojekt SearchEngine(?):

1. Generate and index transkripted german umlauts ("ä"->"ae", "ö"->"oe")
1. Auto-complete/"Suggest search terms while typing" (supported by ElasticSearch)
1. Instant-search/"Show results while typing" (supported by ElasticSearch)
1. Auto-Suggest/"Did you mean?"  (feasible by ElasticSearch)
1. Location Based Search (Jona finds Rapperswil finds St.Gallen finds Switzerland...)

Folge-Folgepojekt(??) oder Out-of-Scope(!):

1. Combined terms based on enhanced "synonym and translation vocabulary" ("vocabulary")
1. Auto-Correct with n-gram search (Swissoto=>Swissphoto, Ortofoto=>Orthofoto)
1. Google Search Optimization (opensearch etc.)
1. Recommender System, etc....

Metadata (AP2): 

1. Enhancement: Vocabulary rules
1. Bug: Inconsistent vocabulary: no plural
1. Enhancement: List combined AND single terms
1. Bug: Keywords in Abstract (inconsistency - pls. coordinate)
1. Enhancement: Provide meaningful non-technical titles (e.g. no underscores in titles)
1. Enhancement: avoid "ae" umlauts...
1. Enhancement: Consistent use of Datenherr/owner (e.g. Swisstopo or Bundesamt...?)
1. Enhancement: Extend vocabulary with Kartografie, Kartographie, Photo, Foto)

GUI:
 
1. If resultset is 0, give good response: "Nothing found. Search with "*", change your search or browse through the dataset"
1. Sitemap for Google Search.
1. ...?
