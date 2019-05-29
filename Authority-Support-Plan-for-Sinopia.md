## Overview

### Lookups in Sinopia
For a full list of lookups available in Sinopia, whether through the QaServer architecture or by other means, see this [list of lookup configurations used by Sinopia](https://github.com/LD4P/sinopia_editor/blob/master/static/spoofedFilesFromServer/fromSinopiaServer/lookupConfig.json), or check the [Profile Editor](https://profile-editor.sinopia.io/) Property Template setup, where you'll see a list of all available lookups in the URI dropdown under Values.

### Usage of QaServer in Sinopia

Authorities/Data Sources are expected to be used in Sinopia in two ways.

* ![Entity Selection](images/EntitySelection.png) - The authority is used to create an autocomplete field or a lookup modal to facilitate catalogers selecting an entity to populate the value(s) of a field.  (e.g. genre being selected from LoC Genre/Form)
* ![Copy To Record](images/CopyToRecord.png) - Values related to a single entity/work are copied used to stub many fields in a record being created.  (e.g. Shared-VDE values populate most of a new work's fields)

## Authorities Available Via QA

### Active Authorities 

The following is a list of authorities required by LD4P that are currently functional and ready for use via QA today.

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


### Proposed and Under Development Authorities

To see the authorities requested, but are not yet active please see: https://github.com/LD4P/qa_server/projects/1.

You can propose an authority by [creating a new Issue](https://github.com/LD4P/qa_server/issues/new/choose) for LD4P/qa_server.  (Choose `Get started` beside 'Request a New Dataset for QA:') For more information on requesting a new authority please see: [Request a New Dataset for QA](https://wiki.duraspace.org/display/LD4P2/Request+a+New+Dataset+For+QA)

