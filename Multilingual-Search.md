Syntax: AND "&", OR "", NOT "!" (Zukunft: term proximity)

Tags-Wort-Tabelle (id, tag_de, tag_en, tag_fr):

    12,Wald,forest,forêt
    ...

Tags-Synonym-Tabelle de:

    12,Wald,Forstgebiet,Gehölz,...
    ...

Tags-Synonym-Tabelle en:

    12,forest,woods,...
    ...

Metadata-Tabelle (nach update mit Tags-Tabelle):

    GUID, lang, title, abstract, tsv_de(=title+abstract+tags_de+tags_de_synonyms), tsv_en (=...)
    GUI01, de, Wald..., xxxxxxxx, ... manytomany=(12,14)
    GUI02, en, Forest, xxxxxxxx, ...

Such-Beispiele:

    /api/search/?query=forstgebiet+Kt.ZH&language=de
    /api/search/?query=forest+Kt.ZH&language=en (Sucht 'forest' in title etc und in Tags)
    /api/search/?query=&language=de&tags=12 (gemeint war 'Wald')
    /api/search/?query=Inventar+Kt.ZH&language=de&tags=12 (Suche: query und tags sind AND verknüpft)

.