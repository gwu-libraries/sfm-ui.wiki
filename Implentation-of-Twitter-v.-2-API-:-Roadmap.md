07/06/22

This document provides an overview of changes in the Twitter v. 2 API/twarc2 and a roadmap for implementation in SFM.

## Summary of changes

### Authentication

* Rate limits/monthly quotas, allowed endpoints, and allowed operators depend on the user's [access level](https://developer.twitter.com/en/docs/twitter-api/getting-started/about-twitter-api#v2-access-level).
* Users can either provide consumer key/secret or a bearer token. Bearer token may have some advantages.
* Currently, no way to check the user's quota via API.

### All types of harvest

* Users can specify which types of [expansions](https://developer.twitter.com/en/docs/twitter-api/expansions) they prefer to receive. By default, twarc2 retrieves all available expansions.  

### Search

* For the [retrospective search](https://developer.twitter.com/en/docs/twitter-api/tweets/search/api-reference/get-tweets-search-all), option to supply from/to date parameters.
* Retrospective search available only to users with [Academic Research access](https://developer.twitter.com/en/docs/twitter-api/getting-started/about-twitter-api#v2-access-level).
* New [search operators](https://developer.twitter.com/en/docs/twitter-api/tweets/search/integrate/build-a-query) are available, some only for Academic Research level.

### Stream (filter)

* Number of [matching rules](https://developer.twitter.com/en/docs/twitter-api/tweets/filtered-stream/introduction) limited by access level
* Rules can contain complex queries -- it is recommended to construct a sufficiently targeted query in order to avoid running over quotas.
* Multiple matching rules are applied to the same stream, as opposed to running one stream per query (as in version 1).

### Timeline

* Similar to v.1 but includes additional [options for refinement](https://developer.twitter.com/en/docs/twitter-api/tweets/timelines/migrate).

### Sample

* Sample stream in v.1 will be turned off in October 2022.

## 