## Implementation Process

Creating a connection to a vocabulary is a multi-step process.

By metadata team...
1) open an issue in github and add the following information
2) identify a primary coordinator to shepherd the authority through the creation and maintenance process (if there are disagreements, this person will serve as the arbiter making the final judgement on how best to support the authority)
3) identify URL to downloadable RDF
4) (optionally, if available) identify URL to documentation on API for working with linked data with a direct connection to the authority

_NOTE: For most authorities, caching is preferred over direct access to allow for refinement of indexing and extended context provided to users.  But it is good to know if an authority has the option for direct connection._

By technical team... 
1) If possible, make a direct connection to the authority (available for only a few authorities)
2) If not possible to direct connect or to allow more control, download authority RDF and cache triples in the LD4P authority caching system
3) Configure basic access to the authority through QA lookup system

By authority owner...  (Steven Folsom can help you with how to do this documentation)
1) create/refine the tab for the authority in [Indexing of External Data for Look-ups](https://docs.google.com/spreadsheets/d/1rPvEoP9iYNkxJ0eWC8gXe3ci7e6mhW0da59xkGhadi0/edit#gid=1627953125) (spreadsheet)
    * (Col A) define entities for sub-setting the search results (e.g. person, organization, etc.)
    * (Col B) define [ldpath](https://marmotta.apache.org/ldpath/language.html) to important data for indexing or display
    * (Col C) indicate which data should be in the index (influences search results); see also Col F
    * (Col D) indicate which data should be included in the extended context displayed to users through the UI to aid in the accurate selection of an entity
    * (Col F) provide additional notes on indexing process that will be used to refine search results

By technical team...
1) refine the indexing process in the data cache layer based on Col C and Col F
2) refine the data returned from the data cache layer based on the extended context identified in Col D
3) refine the QA normalization layer to return data based on the extended context identified in Col D

By metadata team...
1) write [validation tests](Writing-Tests-for-an-Authority) to evaluate the accuracy of the indexing

## Authority Implementation Status

| Authority | Direct Connection (uncommon) | Data Cached (most common) | Connection to Cache | Extended Context | Indexing | Comments | Coordinator |
| --------- | ---------------------------- | ------------------------- | ------------------- | ---------------- | -------- | -------- | ----------- |
| LOCNAMES_RWO_LD4L_CACHE |  |  |  |  |  |  |  |
| LOCNAMES_LD4L_CACHE |  |  |  |  |  |  |  |
| LOCSUBJECTS_LD4L_CACHE |  |  |  |  |  |  |  |
| LOCGENRES_LD4L_CACHE |  |  |  |  |  |  |  |
| LOCDEMOGRAPHICS_LD4L_CACHE |  |  |  |  |  |  |  |
| LOCPERFORMANCE_LD4L_CACHE |  |  |  |  |  |  |  |
| MESH_NLM_LD4L_CACHE |  |  |  |  |  |  |  |
| GEONAMES_LD4L_CACHE |  |  |  |  |  |  |  |
| OCLCFAST_LD4L_CACHE |  |  |  |  |  |  |  |
| GETTY_AAT_LD4L_CACHE |  |  |  |  |  |  |  |
| GETTY_TGN_LD4L_CACHE |  |  |  |  |  |  |  |
| GETTY_ULAN_LD4L_CACHE |  |  |  |  |  |  |  |
| DBPEDIA_LD4L_CACHE |  |  |  |  |  |  |  |
| SHAREVDE_CKB_LD4L_CACHE |  |  |  |  |  |  |  |
| SHAREVDE_insititions_LD4L_CACHE |  |  |  |  |  |  |  |
| ISNI |  |  |  |  |  |  |  |
| WIKIDATA |  |  |  |  |  |  |  |
| NALT_LD4L_CACHE |  |  |  |  |  |  |  |
| AGROVOC_LD4L_CACHE |  |  |  |  |  |  |  |
