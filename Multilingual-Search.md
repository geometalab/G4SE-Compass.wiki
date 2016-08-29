Syntax: AND "&", OR "", NOT "!" (Zukunft: term proximity)

Tags-Tabelle (de,en,fr):

    tag_de, tag_en, tag_fr
    Wald, forest, forêt
    ...

Tags-Synonym-Tabelle de:

    Forstgebiet=>Wald, ...
    ...

Tags-Synonym-Tabelle fr:

    forêt=>xxx, ...
    ...
Metadata-Tabelle (nach update mit Tags-Tabelle):

    GUID, lang, title, abstract (tsv_de=title+abstract+tags_de, tsv_en=...)
    GUI01, de, Wald..., xxxxxxxx, 
    GUI02, en, Forest., xxxxxxxx, 

Such-Beispiele:

    /api/search/?query=forstgebiet+Kt.ZH&language=de
    /api/search/?query=&language=de&tags=wald
    /api/search/?query=forstgebiet+Kt.ZH&language=de&tags=wald (query und tags sind AND verknüpft)

.