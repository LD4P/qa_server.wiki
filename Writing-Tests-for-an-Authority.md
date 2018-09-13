## Overview

The purpose of testing is to determine the health of the system and its ability to return accurate results within a reasonable amount of time.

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

**Used to Test Services:** 





## Accuracy Test

**Purpose:** Determine if a search for a specific term has the desired result within the first few search results.


## Performance Test

**Purpose:** Run overtime to track the how quickly search results are returned by the system.

