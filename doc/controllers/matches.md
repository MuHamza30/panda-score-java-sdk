# Matches

```java
MatchesController matchesController = client.getMatchesController();
```

## Class Name

`MatchesController`

## Methods

* [Get Lives](../../doc/controllers/matches.md#get-lives)
* [Get Matches](../../doc/controllers/matches.md#get-matches)
* [Get Matches Past](../../doc/controllers/matches.md#get-matches-past)
* [Get Matches Running](../../doc/controllers/matches.md#get-matches-running)
* [Get Matches Upcoming](../../doc/controllers/matches.md#get-matches-upcoming)
* [Get Matches Match Id or Slug](../../doc/controllers/matches.md#get-matches-match-id-or-slug)
* [Get Matches Match Id or Slug Opponents](../../doc/controllers/matches.md#get-matches-match-id-or-slug-opponents)


# Get Lives

List currently running live matches, available from pandascore with live websocket data.

```java
CompletableFuture<List<Live>> getLivesAsync(
    final GetLivesPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | [`GetLivesPage`](../../doc/models/containers/get-lives-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Live>`](../../doc/models/live.md)

## Example Usage

```java
GetLivesPage page = GetLivesPage.fromNumber(
    1
);
Integer perPage = 5;

matchesController.getLivesAsync(page, perPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 401 | Unauthorized | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 403 | Forbidden | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 404 | Not found | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 422 | Unprocessable Entity | [`Error400Exception`](../../doc/models/error-400-exception.md) |


# Get Matches

List matches

```java
CompletableFuture<List<Match>> getMatchesAsync(
    final FilterOverMatches filter,
    final SearchOverMatches search,
    final List<SortOverMatchEnum> sort,
    final RangeOverMatches range,
    final GetMatchesPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `filter` | [`FilterOverMatches`](../../doc/models/filter-over-matches.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverMatches`](../../doc/models/search-over-matches.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverMatchEnum>`](../../doc/models/sort-over-match-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverMatches`](../../doc/models/range-over-matches.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetMatchesPage`](../../doc/models/containers/get-matches-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Match>`](../../doc/models/match.md)

## Example Usage

```java
FilterOverMatches filter = new FilterOverMatches.Builder()
    .detailedStats(true)
    .build();

SearchOverMatches search = new SearchOverMatches.Builder()
    .name("Finals")
    .build();

List<SortOverMatchEnum> sort = Arrays.asList(
    SortOverMatchEnum.TOURNAMENT_ID,
    SortOverMatchEnum.SCHEDULED_AT
);

RangeOverMatches range = new RangeOverMatches.Builder()
    .beginAt(Arrays.asList(
        DateTimeHelper.fromRfc8601DateTime("2019-04-08T17:00:00Z"),
        DateTimeHelper.fromRfc8601DateTime("2019-10-08T22:00:00Z")
    ))
    .build();

GetMatchesPage page = GetMatchesPage.fromNumber(
    1
);
Integer perPage = 5;

matchesController.getMatchesAsync(filter, search, sort, range, page, perPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 401 | Unauthorized | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 403 | Forbidden | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 404 | Not found | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 422 | Unprocessable Entity | [`Error400Exception`](../../doc/models/error-400-exception.md) |


# Get Matches Past

List past matches

```java
CompletableFuture<List<Match>> getMatchesPastAsync(
    final FilterOverMatches filter,
    final SearchOverMatches search,
    final List<SortOverMatchEnum> sort,
    final RangeOverMatches range,
    final GetMatchesPastPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `filter` | [`FilterOverMatches`](../../doc/models/filter-over-matches.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverMatches`](../../doc/models/search-over-matches.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverMatchEnum>`](../../doc/models/sort-over-match-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverMatches`](../../doc/models/range-over-matches.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetMatchesPastPage`](../../doc/models/containers/get-matches-past-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Match>`](../../doc/models/match.md)

## Example Usage

```java
FilterOverMatches filter = new FilterOverMatches.Builder()
    .detailedStats(true)
    .build();

SearchOverMatches search = new SearchOverMatches.Builder()
    .name("Finals")
    .build();

List<SortOverMatchEnum> sort = Arrays.asList(
    SortOverMatchEnum.TOURNAMENT_ID,
    SortOverMatchEnum.SCHEDULED_AT
);

RangeOverMatches range = new RangeOverMatches.Builder()
    .beginAt(Arrays.asList(
        DateTimeHelper.fromRfc8601DateTime("2019-04-08T17:00:00Z"),
        DateTimeHelper.fromRfc8601DateTime("2019-10-08T22:00:00Z")
    ))
    .build();

GetMatchesPastPage page = GetMatchesPastPage.fromNumber(
    1
);
Integer perPage = 5;

matchesController.getMatchesPastAsync(filter, search, sort, range, page, perPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 401 | Unauthorized | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 403 | Forbidden | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 404 | Not found | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 422 | Unprocessable Entity | [`Error400Exception`](../../doc/models/error-400-exception.md) |


# Get Matches Running

List currently running matches

```java
CompletableFuture<List<Match>> getMatchesRunningAsync(
    final FilterOverMatches filter,
    final SearchOverMatches search,
    final List<SortOverMatchEnum> sort,
    final RangeOverMatches range,
    final GetMatchesRunningPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `filter` | [`FilterOverMatches`](../../doc/models/filter-over-matches.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverMatches`](../../doc/models/search-over-matches.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverMatchEnum>`](../../doc/models/sort-over-match-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverMatches`](../../doc/models/range-over-matches.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetMatchesRunningPage`](../../doc/models/containers/get-matches-running-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Match>`](../../doc/models/match.md)

## Example Usage

```java
FilterOverMatches filter = new FilterOverMatches.Builder()
    .detailedStats(true)
    .build();

SearchOverMatches search = new SearchOverMatches.Builder()
    .name("Finals")
    .build();

List<SortOverMatchEnum> sort = Arrays.asList(
    SortOverMatchEnum.TOURNAMENT_ID,
    SortOverMatchEnum.SCHEDULED_AT
);

RangeOverMatches range = new RangeOverMatches.Builder()
    .beginAt(Arrays.asList(
        DateTimeHelper.fromRfc8601DateTime("2019-04-08T17:00:00Z"),
        DateTimeHelper.fromRfc8601DateTime("2019-10-08T22:00:00Z")
    ))
    .build();

GetMatchesRunningPage page = GetMatchesRunningPage.fromNumber(
    1
);
Integer perPage = 5;

matchesController.getMatchesRunningAsync(filter, search, sort, range, page, perPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 401 | Unauthorized | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 403 | Forbidden | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 404 | Not found | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 422 | Unprocessable Entity | [`Error400Exception`](../../doc/models/error-400-exception.md) |


# Get Matches Upcoming

List upcoming matches

```java
CompletableFuture<List<Match>> getMatchesUpcomingAsync(
    final FilterOverMatches filter,
    final SearchOverMatches search,
    final List<SortOverMatchEnum> sort,
    final RangeOverMatches range,
    final GetMatchesUpcomingPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `filter` | [`FilterOverMatches`](../../doc/models/filter-over-matches.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverMatches`](../../doc/models/search-over-matches.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverMatchEnum>`](../../doc/models/sort-over-match-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverMatches`](../../doc/models/range-over-matches.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetMatchesUpcomingPage`](../../doc/models/containers/get-matches-upcoming-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Match>`](../../doc/models/match.md)

## Example Usage

```java
FilterOverMatches filter = new FilterOverMatches.Builder()
    .detailedStats(true)
    .build();

SearchOverMatches search = new SearchOverMatches.Builder()
    .name("Finals")
    .build();

List<SortOverMatchEnum> sort = Arrays.asList(
    SortOverMatchEnum.TOURNAMENT_ID,
    SortOverMatchEnum.SCHEDULED_AT
);

RangeOverMatches range = new RangeOverMatches.Builder()
    .beginAt(Arrays.asList(
        DateTimeHelper.fromRfc8601DateTime("2019-04-08T17:00:00Z"),
        DateTimeHelper.fromRfc8601DateTime("2019-10-08T22:00:00Z")
    ))
    .build();

GetMatchesUpcomingPage page = GetMatchesUpcomingPage.fromNumber(
    1
);
Integer perPage = 5;

matchesController.getMatchesUpcomingAsync(filter, search, sort, range, page, perPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 401 | Unauthorized | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 403 | Forbidden | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 404 | Not found | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 422 | Unprocessable Entity | [`Error400Exception`](../../doc/models/error-400-exception.md) |


# Get Matches Match Id or Slug

Get a single match by ID or by slug

```java
CompletableFuture<Match> getMatchesMatchIdOrSlugAsync(
    final MatchIDOrSlug matchIdOrSlug)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `matchIdOrSlug` | [`MatchIDOrSlug`](../../doc/models/containers/match-id-or-slug.md) | Template, Required | A match ID or slug |

## Response Type

[`Match`](../../doc/models/match.md)

## Example Usage

```java
MatchIDOrSlug matchIdOrSlug = MatchIDOrSlug.fromNumber(
    194
);

matchesController.getMatchesMatchIdOrSlugAsync(matchIdOrSlug).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 401 | Unauthorized | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 403 | Forbidden | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 404 | Not found | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 422 | Unprocessable Entity | [`Error400Exception`](../../doc/models/error-400-exception.md) |


# Get Matches Match Id or Slug Opponents

List opponents (player or teams) for the given match

```java
CompletableFuture<MatchOpponentsObject> getMatchesMatchIdOrSlugOpponentsAsync(
    final MatchIDOrSlug matchIdOrSlug)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `matchIdOrSlug` | [`MatchIDOrSlug`](../../doc/models/containers/match-id-or-slug.md) | Template, Required | A match ID or slug |

## Response Type

[`MatchOpponentsObject`](../../doc/models/containers/match-opponents-object.md)

## Example Usage

```java
MatchIDOrSlug matchIdOrSlug = MatchIDOrSlug.fromNumber(
    194
);

matchesController.getMatchesMatchIdOrSlugOpponentsAsync(matchIdOrSlug).thenAccept(result -> {
    // TODO success callback handler
    result.match(new MatchOpponentsObject.Cases<Void>() {
        @Override
        public Void matchTeamOpponentsObject(MatchTeamOpponentsObject matchTeamOpponentsObject) {
            System.out.println(matchTeamOpponentsObject);
            return null;
        }

        @Override
        public Void matchPlayerOpponentsObject(MatchPlayerOpponentsObject matchPlayerOpponentsObject) {
            System.out.println(matchPlayerOpponentsObject);
            return null;
        }
    });
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 401 | Unauthorized | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 403 | Forbidden | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 404 | Not found | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 422 | Unprocessable Entity | [`Error400Exception`](../../doc/models/error-400-exception.md) |

