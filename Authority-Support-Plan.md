## Overview

### Usage of QaServer in Sinopia

Authorities/Data Sources are expected to be used in Sinopia in two ways.

* ![Entity Selection](images/EntitySelection.png) - The authority is used to create an autocomplete field or a lookup modal to facilitate catalogers selecting an entity to populate the value(s) of a field.  (e.g. genre being selected from LoC Genre/Form)
* ![Copy To Record](images/CopyToRecord.png) - Values related to a single entity/work are copied used to stub many fields in a record being created.  (e.g. Shared-VDE values populate most of a new work's fields)


### Authorities

This document provides a list of authorities that have been identified as useful for the LD4P grant.  The document lists authorities in three sections.

* [Active Authorities](#active-authorities) - list of authorities required by LD4P grant that have working connections
* [Under Development Authorities](#under-development-authorities) - list of authorities that are not yet connected but are planned to be added for use in the LD4P grant
* [Under Consideration Authorities](#under-consideration-authorities) - list of authorities that are under consideration for support
* [Proposed Authorities](#proposed-authorities) - list of authorities that have been requested for use in the LD4P grant
* [Other Authorities](#other-authorities) - list of authorities that are in use or of interest for this grant that will not be directly supported by the QaServer architecture


## Authorities

### Active Authorities

The following is a list of authorities required by LD4P that are currently functional and ready for use today.  

| Authority | Configuration Name | Primary Usage | Comments |
| --------- | ------------------ | ------------- | -------- |
| [GeoNames](https://www.geonames.org/) | geonames_ld4l_cache | ![Entity Selection](images/EntitySelection.png) | |
| [Getty AAT](https://www.getty.edu/research/tools/vocabularies/aat/) | getty_aat_ld4l_cache | ![Entity Selection](images/EntitySelection.png) | Art & Architecture Thesaurus |
| [Getty ULAN](https://www.getty.edu/research/tools/vocabularies/ulan/) | getty_ulan_ld4l_cache | ![Entity Selection](images/EntitySelection.png) | Union List of Artist Names |
| [LCGFT](http://id.loc.gov/authorities/genreForms.html) | locgenres_ld4l_cache | ![Entity Selection](images/EntitySelection.png) | Genre/Form |
| [LCNAF](http://id.loc.gov/authorities/names.html) | locnames_ld4l_cache | ![Entity Selection](images/EntitySelection.png) | Names Authority File |
| [LCSH](http://id.loc.gov/authorities/subjects.html) | locsubjects_ld4l_cache | ![Entity Selection](images/EntitySelection.png) | Subject Headings |
| [MeSH](https://meshb.nlm.nih.gov) | mesh_ld4l_cache | ![Entity Selection](images/EntitySelection.png) | Medical Subject Headings |
| [OCLC FAST](https://www.oclc.org/research/themes/data-science/fast.html) | oclcfast_ld4l_cache | ![Entity Selection](images/EntitySelection.png) | |

There are additional active authorities supported by QaServer.  They are not listed here because they have not been identified as required for the LD4P grant.  You can get the full list of authorities, supported sub-authorities, and the URL for accessing them at (https://lookup.ld4l.org/authority_list).  You can also [check the status](https://lookup.ld4l.org/check_status) of a specific authority to determine if your inability to get data is because your query doesn't have any results or the authority is down.


### Under Development Authorities

The following is a list of authorities that we intend to support, but are not yet active.

| Issue | Authority | Proposed Configuration Name | Primary Usage | Comments |
| ----- | --------- | ------------------ | ------------- | -------- |
| [13](https://github.com/LD4P/qa_server/issues/13) | [LCMPT](http://id.loc.gov/authorities/names.html) | locmpt_ld4l_cache | ![Entity Selection](images/EntitySelection.png) | Performance Mediums |
| [14](https://github.com/LD4P/qa_server/issues/14) | [ISNI](http://www.isni.org/) | isni_ld4l_cache or isni_direct | ![Entity Selection](images/EntitySelection.png) | Pending issues with downloads. See issue for more information. |
| [15](https://github.com/LD4P/qa_server/issues/15) | [Wikidata](https://www.wikidata.org/) | wikidata_direct | ![Entity Selection](images/EntitySelection.png) | Pending further definition of requirements |


### Under Consideration Authorities

The following list of authorities are under consideration for using through the QaServer architecture.  Contact the Sinopia team for status on these authorities.

| Issue | Authority | Proposed Configuration Name | Primary Usage | Comments |
| ----- | --------- | ------------------ | ------------- | -------- |
| [16](https://github.com/LD4P/qa_server/issues/16) | [Share-VDE](http://www.share-vde.org/)  | share_vde_ld4l_cache  | ![Copy To Record](images/CopyToRecord.png) | |
| [18](https://github.com/LD4P/qa_server/issues/18) | Sinopia Data | TBD  | ![Copy To Record](images/CopyToRecord.png) | Should Sinopia Data be cached with search through QA that allows a new record to be based on an existing Sinopia record? |
| [17](https://github.com/LD4P/qa_server/issues/17) | [Discogs](https://www.discogs.com/)  | TBD  | ![Copy To Record](images/CopyToRecord.png) | Under exploration by Cornell. |


### Proposed Authorities

The following list includes authorities that have be requested, but no action has been taken yet.

| Issue | Authority | Proposed Configuration Name | Primary Usage | Comments |
| ----- | --------- | ------------------ | ------------- | -------- |

None at this time.  

You can propose an authority by [creating a new Issue](https://github.com/LD4P/qa_server/issues/new/choose) for LD4P/qa_server.  (Choose `Get started` beside 'Request a New Dataset for QA:')



### Other Authorities

The following authorities are expected to be used by Sinopia for lookups, but are accessed by a means other than the QaServer architecture.  There are *NO* plans at this time to convert any of these authorities into a format accessible by QaServer.

For a full list of lookups available in Sinopia, whether through the QaServer architecture or by other means, see this [list of lookup configurations used by Sinopia](https://github.com/LD4P/sinopia_editor/blob/master/static/spoofedFilesFromServer/fromSinopiaServer/lookupConfig.json), or check the [Profile Editor](https://profile-editor.sinopia.io/) Property Template setup, where you'll see a list of all available lookups in the URI dropdown under Values.

| Authority | Comments | Available in Sinopia? (as of May 2019) |
| :-------- | -------- | ---------- | 
| [RDA Registry](http://www.rdaregistry.info/) | | no |
| [MARC relator terms](http://id.loc.gov/vocabulary/relators) | | yes |
| [carrier](http://id.loc.gov/vocabulary/carriers) | | yes |
| [class schedule used](http://id.loc.gov/vocabulary/classSchemes) | | yes |
| [color](http://id.loc.gov/vocabulary/mcolor) | | yes |
| [content type](http://id.loc.gov/vocabulary/contentTypes) | | yes |
| [description authentication](http://id.loc.gov/vocabulary/marcauthen) | | yes |
| [description conventions](http://id.loc.gov/vocabulary/descriptionConventions) | | yes |
| [encoding level](http://mlvlp04.loc.gov:8080/vocabulary/menclvl) | | yes |
| [illustrative content](http://id.loc.gov/vocabulary/millus) | | yes |
| [intended audience](http://id.loc.gov/vocabulary/maudience) | | yes |
| [language](http://id.loc.gov/vocabulary/languages) | | yes |
| [media type](http://id.loc.gov/vocabulary/mediaTypes) | | yes |
| [mode of issuance](http://id.loc.gov/vocabulary/issuance) | | yes |
| [applied material](http://id.loc.gov/vocabulary/mmaterial) | | yes |
| [aspect ratio](http://id.loc.gov/vocabulary/maspect) | | yes |
| [base material](http://id.loc.gov/vocabulary/mmaterial) | | yes |
| [broadcast standard](http://id.loc.gov/vocabulary/mbroadstd) | | yes |
| [file type](http://id.loc.gov/vocabulary/mfiletype) | | yes |
| [form of musical notation](http://id.loc.gov/vocabulary/mmusnotation) | | yes |
| [format of notated music](http://id.loc.gov/vocabulary/mmusicformat) | | yes |
| [frequency](http://id.loc.gov/vocabulary/frequencies) | | yes |
| [genre/form scheme](http://id.loc.gov/vocabulary/genreFormSchemes) | | yes |
| [groove characteristics](http://id.loc.gov/vocabulary/mgroove) | | yes |
| [layout](http://id.loc.gov/vocabulary/mlayout) | | yes |
| [playback channels](http://id.loc.gov/vocabulary/mplayback) | | yes |
| [polarity](http://id.loc.gov/vocabulary/mpolarity) | | yes |
| [production method](http://id.loc.gov/vocabulary/mproduction) | | yes |
| [recording medium](http://id.loc.gov/vocabulary/mrecmedium) | | yes |
| [regional encoding](http://id.loc.gov/vocabulary/mregencoding) | | yes |
| [sound content](http://id.loc.gov/vocabulary/msoundcontent) | | yes |
| [special playback characteristics](http://id.loc.gov/vocabulary/mplayback) | | yes |
| [type of recording](http://id.loc.gov/vocabulary/mrectype) | | yes |

Most, if not all, of these are already supported in BFE using LOC suggest api.