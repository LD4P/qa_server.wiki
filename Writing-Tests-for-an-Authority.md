## Overview

The purpose of testing is to determine the health of the system and its ability to return accurate results within a reasonable amount of time.

Feel free to just follow the pattern of writing a test as described in this file.  Note that indentation matters, so be sure your tests indent the same amount as the tests already in the file.  If you want to dig in and understand YAML, the following resources may be helpful (listed from most likely to be helpful to more complex).

* [YAML Tutorial](https://rhnh.net/2011/01/31/yaml-tutorial/)
* [YAML Syntax](https://learn.getgrav.org/advanced/yaml)
* [Dave's YAML Primer](https://github.com/darvid/trine/wiki/YAML-Primer)
* [YAML Specification](http://yaml.org/spec/1.2/spec.html)


### Services Being Tested

There are two services provided by QaServer.

* ![Search Query](images/SearchQueryService.png) - A query string is passed to the search facility of the authority and a set of potential matching terms are returned.
* ![Term Fetch](images/TermFetchService.png) - The URI or ID of a specific term is passed to the authority and all available data for the term is returned.

### Kinds of Tests

* [Connection Test](#connection-test) - Can I get data from the system now?
* [Accuracy Test](#accuracy-test) - Do I get the expected data?
* [Performance Test](#performance-test) - How long does it take to get data?

## Creating the Test File

**Location of File:**  [lib/generators/qa_server/templates/config/authorities/linked_data/scenarios](https://github.com/LD4P/qa_server/tree/master/lib/generators/qa_server/templates/config/authorities/linked_data/scenarios)

**Filename:** authority + service + 'validation.yml'  (e.g. [geonames_ld4l_cache_validation.yml](https://github.com/LD4P/qa_server/blob/master/lib/generators/qa_server/templates/config/authorities/linked_data/scenarios/geonames_ld4l_cache_validation.yml))

Deciding the service value to use...

* _ld4l_cache_ - For most authorities, the data will be cached in services.ld4l.org system.  Use this as the service to identify that the data is coming from services.ld4l.org cache.
* _direct_ - If data will be accessed directly from the authority using the authority provided API, then use this as the service to identify that the data is coming directly from the external authority.

### Initial Content:

\* Required

|    | Field | Value Type | Example Value | Comments |
| -- | ----- | ---------- | ------------- | -------- |
| * | authority | _no value_ | | The following will define characteristics that apply to all scenarios. |
| * | service | string | ld4l_cache | Which service is providing the data. |

NOTE: `service:` must be indented 2 spaces on the line after `authority:` which has no indentation. 

**Example:**

All files should initially be created with the following as the starting point for the file.  The only thing that might change is the name of the service.  Typically, this will be `ld4l_cache` or `direct`.  And most commonly, it will be `ld4l_cache`.

```
---
authority:
  service: ld4l_cache
```

To see the `authority:` section in context, explore any of the validation files in the [scenarios directory](https://github.com/LD4P/qa_server/tree/master/lib/generators/qa_server/templates/config/authorities/linked_data/scenarios).


## Connection Test

**Purpose:** Determine if QA can retrieve data at this moment in time from an authority.

**Used to Test Services:** ![Search Query](images/SearchQueryService.png) ![Term Fetch](images/TermFetchService.png)

### Search Connection Test

\* Required

|    | Field | Value Type | Example Value | Comments |
| -- | ----- | ---------- | ------------- | -------- |
| * | query | string | animation | |
|   | subauth | string | organization | The supported subauths are defined in the configuration file for the authority. |


**Example Tests:**

Run a query for 'animation'.  If sub-authorities are supported by the authority, it will search all sub-authorities.
```
  -
    query: animation
```

Run a query for 'animation' searching only the 'intangible' sub-authority.
```
  -
    query: animation
    subauth: intangible
```

### Term Connection Test

\* Required

|    | Field | Value Type | Example Value | Comments |
| -- | ----- | ---------- | ------------- | -------- |
| * | identifier | string | "http://id.loc.gov/authorities/genreForms/gf2011026141" | URI or ID |


**Example Tests:**

Fetch the term with specified URI
```
  -
    identifier: "http://id.loc.gov/authorities/genreForms/gf2011026141"
```

Fetch the term with specified ID
```
  -
    identifier: '1914919'
```


## Accuracy Test

**Purpose:** Determine if a search for a specific term has the desired result within the first few search results.

**Used to Test Services:** ![Search Query](images/SearchQueryService.png)

\* Required

|    | Field | Value Type | Example Value | Comments |
| -- | ----- | ---------- | ------------- | -------- |
| * | query | string | animation | |
|   | subauth | string | organization | The supported subauths are defined in the configuration file for the authority. |
| * | position | integer | 10 | The subject_uri must be in the results by position for this test to pass. |
| * | subject_uri | string | "http://id.loc.gov/authorities/genreForms/gf2011026703" | The URI that is expected to be in the results. |
|   | replacements | _no value_ | | Replacements are identified on following lines by indenting two spaces each replacement line.
|   | maximumRecords | string | '20' | This is typically specified because the default is '4'.  For accuracy tests, the value is usually set to '20' to test whether the expected value appears in the first 20 results. | 


**Example Tests:**

Run a query for 'Casebooks'.  If sub-authorities are supported by the authority, it will search all sub-authorities.  It will look in the first 20 results for the subject_uri.  If it is in the first 10 (by position value), the test passes.  If it is in 11-20, the test gets a warning.  If it is not in the first 20, the test fails.
```
  -
    query: Casebooks
    position: 10
    subject_uri: "http://id.loc.gov/authorities/genreForms/gf2011026115"
    replacements:
      maxRecords: '20'
```

## Performance Test

**Purpose:** Run overtime to track the how quickly search results are returned by the system.

**Used to Test Services:** ![Search Query](images/SearchQueryService.png) ![Term Fetch](images/TermFetchService.png)

***The infrastructure for performance tests has not been implemented yet.  Documentation of YML fields TBD.***

