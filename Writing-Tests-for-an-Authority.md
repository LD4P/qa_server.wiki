## Overview

The purpose of testing is to determine the health of the system and its ability to return accurate results within a reasonable amount of time.

You are probably best just following the pattern of writing a test as described in this file.  The one thing to keep in mind is that indentation matters, so be sure your tests indent the same amount as the tests already in the file.  If you want to understand YAML, the following resources may be helpful (listed from most likely to be helpful to more complex).

* [YAML Syntax](https://learn.getgrav.org/advanced/yaml)
* [Dave's YAML Primer](https://github.com/darvid/trine/wiki/YAML-Primer)
* [YAML Tutorial](https://rhnh.net/2011/01/31/yaml-tutorial/)
* [YAML Specification](http://yaml.org/spec/1.2/spec.html)


### Services Being Tested

There are two services provided by QaServer.

* ![Search Query](images/SearchQueryService.png) - A query string is passed to the search facility of the authority and a set of potential matching terms are returned.
* ![Term Fetch](images/TermFetchService.png) - The URI or ID of a specific term is passed to the authority and all available data for the term is returned.

### Kinds of Tests

* [Connection Test](#connection-test) - Can I get data from the system now?
* [Accuracy Test](#accuracy-test) - Do I get the expected data?
* [Performance Test](#performance-test) - How long does it take to get data?

## Connection Test

**Purpose:** Determine if QA can retrieve data at this moment in time from an authority.

**Used to Test Services:** ![Search Query](images/SearchQueryService.png) ![Term Fetch](images/TermFetchService.png)

### Search Connection Test

| Required/ Optional | Field | Value Type | Example Value | Comments |
| ----------------- | ----- | ---------- | ------------- | -------- |
| Required | query | string | animation | |
| Optional | subauth | string | organization | The supported subauths are defined in the configuration file for the authority. |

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

| Required/ Optional | Field | Value Type | Example Value | Comments |
| ----------------- | ----- | ---------- | ------------- | -------- |
| Required | identifier | string | "http://id.loc.gov/authorities/genreForms/gf2011026141" | URI or ID |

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

| Required/ Optional | Field | Value Type | Example Value | Comments |
| ----------------- | ----- | ---------- | ------------- | -------- |
| Required | query | string | animation | |
| Optional | subauth | string | organization | The supported subauths are defined in the configuration file for the authority. |
| Required | position | integer | 10 | The subject_uri must be in the results by position for this test to pass. |
| Required | subject_uri | string | "http://id.loc.gov/authorities/genreForms/gf2011026703" | The URI that is expected to be in the results. |
| Typical  | replacements | _no value_ | | Replacements are identified on following lines by indenting two spaces each replacement line.
| Typical  | maximumRecords | string | '20' | This is typically specified because the default is '4'.  For accuracy tests, the value is usually set to '20' to test whether the expected value appears in the first 20 results. | 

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

