# Leagues

```java
LeaguesController leaguesController = client.getLeaguesController();
```

## Class Name

`LeaguesController`

## Methods

* [Get Leagues](../../doc/controllers/leagues.md#get-leagues)
* [Get Leagues League Id or Slug](../../doc/controllers/leagues.md#get-leagues-league-id-or-slug)
* [Get Leagues League Id or Slug Matches](../../doc/controllers/leagues.md#get-leagues-league-id-or-slug-matches)
* [Get Leagues League Id or Slug Matches Past](../../doc/controllers/leagues.md#get-leagues-league-id-or-slug-matches-past)
* [Get Leagues League Id or Slug Matches Running](../../doc/controllers/leagues.md#get-leagues-league-id-or-slug-matches-running)
* [Get Leagues League Id or Slug Matches Upcoming](../../doc/controllers/leagues.md#get-leagues-league-id-or-slug-matches-upcoming)
* [Get Leagues League Id or Slug Series](../../doc/controllers/leagues.md#get-leagues-league-id-or-slug-series)
* [Get Leagues League Id or Slug Tournaments](../../doc/controllers/leagues.md#get-leagues-league-id-or-slug-tournaments)


# Get Leagues

List leagues

```java
CompletableFuture<List<League>> getLeaguesAsync(
    final SearchOverLeagues search,
    final List<SortOverLeagueEnum> sort,
    final RangeOverLeagues range,
    final FilterOverLeagues filter,
    final GetLeaguesPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `search` | [`SearchOverLeagues`](../../doc/models/search-over-leagues.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverLeagueEnum>`](../../doc/models/sort-over-league-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverLeagues`](../../doc/models/range-over-leagues.md) | Query, Optional | Options to select results within ranges |
| `filter` | [`FilterOverLeagues`](../../doc/models/filter-over-leagues.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `page` | [`GetLeaguesPage`](../../doc/models/containers/get-leagues-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<League>`](../../doc/models/league.md)

## Example Usage

```java
SearchOverLeagues search = new SearchOverLeagues.Builder()
    .name("Contenders")
    .build();

List<SortOverLeagueEnum> sort = Arrays.asList(
    SortOverLeagueEnum.NAME,
    SortOverLeagueEnum.ENUM_MODIFIED_AT
);

RangeOverLeagues range = new RangeOverLeagues.Builder()
    .modifiedAt(Arrays.asList(
        DateTimeHelper.fromRfc8601DateTime("2019-04-08T17:00:00Z"),
        DateTimeHelper.fromRfc8601DateTime("2019-10-08T22:00:00Z")
    ))
    .build();

GetLeaguesPage page = GetLeaguesPage.fromNumber(
    1
);
Integer perPage = 5;

leaguesController.getLeaguesAsync(search, sort, range, null, page, perPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
[
  {
    "id": 4566,
    "image_url": "https://cdn.dev.pandascore.co/images/league/image/4566/600px-Copa_Elite_Six.png",
    "modified_at": "2021-04-20T11:28:53Z",
    "name": "Copa Elite Six",
    "series": [
      {
        "begin_at": "2021-04-20T16:00:00Z",
        "description": null,
        "end_at": "2021-04-24T22:00:00Z",
        "full_name": "Stage 1 2021",
        "id": 3566,
        "league_id": 4566,
        "modified_at": "2021-04-20T11:30:15Z",
        "name": "Stage 1",
        "season": "",
        "slug": "r6-siege-copa-elite-six-stage-1-2021",
        "tier": "b",
        "winner_id": null,
        "winner_type": null,
        "year": 2021
      }
    ],
    "slug": "r6-siege-copa-elite-six",
    "url": null,
    "videogame": {
      "current_version": null,
      "id": 24,
      "name": "Rainbow 6 Siege",
      "slug": "r6-siege"
    }
  }
]
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 401 | Unauthorized | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 403 | Forbidden | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 404 | Not found | [`Error400Exception`](../../doc/models/error-400-exception.md) |
| 422 | Unprocessable Entity | [`Error400Exception`](../../doc/models/error-400-exception.md) |


# Get Leagues League Id or Slug

Get a single league by ID or by slug

```java
CompletableFuture<League> getLeaguesLeagueIdOrSlugAsync(
    final LeagueIDOrSlug leagueIdOrSlug)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `leagueIdOrSlug` | [`LeagueIDOrSlug`](../../doc/models/containers/league-id-or-slug.md) | Template, Required | A league ID or slug |

## Response Type

[`League`](../../doc/models/league.md)

## Example Usage

```java
LeagueIDOrSlug leagueIdOrSlug = LeagueIDOrSlug.fromNumber(
    250
);

leaguesController.getLeaguesLeagueIdOrSlugAsync(leagueIdOrSlug).thenAccept(result -> {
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


# Get Leagues League Id or Slug Matches

List matches of the given league

```java
CompletableFuture<List<Match>> getLeaguesLeagueIdOrSlugMatchesAsync(
    final LeagueIDOrSlug leagueIdOrSlug,
    final FilterOverMatches filter,
    final SearchOverMatches search,
    final List<SortOverMatchEnum> sort,
    final RangeOverMatches range,
    final GetLeaguesLeagueIdOrSlugMatchesPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `leagueIdOrSlug` | [`LeagueIDOrSlug`](../../doc/models/containers/league-id-or-slug.md) | Template, Required | A league ID or slug |
| `filter` | [`FilterOverMatches`](../../doc/models/filter-over-matches.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverMatches`](../../doc/models/search-over-matches.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverMatchEnum>`](../../doc/models/sort-over-match-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverMatches`](../../doc/models/range-over-matches.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetLeaguesLeagueIdOrSlugMatchesPage`](../../doc/models/containers/get-leagues-league-id-or-slug-matches-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Match>`](../../doc/models/match.md)

## Example Usage

```java
LeagueIDOrSlug leagueIdOrSlug = LeagueIDOrSlug.fromNumber(
    250
);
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

GetLeaguesLeagueIdOrSlugMatchesPage page = GetLeaguesLeagueIdOrSlugMatchesPage.fromNumber(
    1
);
Integer perPage = 5;

leaguesController.getLeaguesLeagueIdOrSlugMatchesAsync(leagueIdOrSlug, filter, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Leagues League Id or Slug Matches Past

List past matches for the given league

```java
CompletableFuture<List<Match>> getLeaguesLeagueIdOrSlugMatchesPastAsync(
    final LeagueIDOrSlug leagueIdOrSlug,
    final FilterOverMatches filter,
    final SearchOverMatches search,
    final List<SortOverMatchEnum> sort,
    final RangeOverMatches range,
    final GetLeaguesLeagueIdOrSlugMatchesPastPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `leagueIdOrSlug` | [`LeagueIDOrSlug`](../../doc/models/containers/league-id-or-slug.md) | Template, Required | A league ID or slug |
| `filter` | [`FilterOverMatches`](../../doc/models/filter-over-matches.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverMatches`](../../doc/models/search-over-matches.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverMatchEnum>`](../../doc/models/sort-over-match-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverMatches`](../../doc/models/range-over-matches.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetLeaguesLeagueIdOrSlugMatchesPastPage`](../../doc/models/containers/get-leagues-league-id-or-slug-matches-past-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Match>`](../../doc/models/match.md)

## Example Usage

```java
LeagueIDOrSlug leagueIdOrSlug = LeagueIDOrSlug.fromNumber(
    250
);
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

GetLeaguesLeagueIdOrSlugMatchesPastPage page = GetLeaguesLeagueIdOrSlugMatchesPastPage.fromNumber(
    1
);
Integer perPage = 5;

leaguesController.getLeaguesLeagueIdOrSlugMatchesPastAsync(leagueIdOrSlug, filter, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Leagues League Id or Slug Matches Running

List currently running matches for the given league

```java
CompletableFuture<List<Match>> getLeaguesLeagueIdOrSlugMatchesRunningAsync(
    final LeagueIDOrSlug leagueIdOrSlug,
    final FilterOverMatches filter,
    final SearchOverMatches search,
    final List<SortOverMatchEnum> sort,
    final RangeOverMatches range,
    final GetLeaguesLeagueIdOrSlugMatchesRunningPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `leagueIdOrSlug` | [`LeagueIDOrSlug`](../../doc/models/containers/league-id-or-slug.md) | Template, Required | A league ID or slug |
| `filter` | [`FilterOverMatches`](../../doc/models/filter-over-matches.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverMatches`](../../doc/models/search-over-matches.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverMatchEnum>`](../../doc/models/sort-over-match-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverMatches`](../../doc/models/range-over-matches.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetLeaguesLeagueIdOrSlugMatchesRunningPage`](../../doc/models/containers/get-leagues-league-id-or-slug-matches-running-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Match>`](../../doc/models/match.md)

## Example Usage

```java
LeagueIDOrSlug leagueIdOrSlug = LeagueIDOrSlug.fromNumber(
    250
);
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

GetLeaguesLeagueIdOrSlugMatchesRunningPage page = GetLeaguesLeagueIdOrSlugMatchesRunningPage.fromNumber(
    1
);
Integer perPage = 5;

leaguesController.getLeaguesLeagueIdOrSlugMatchesRunningAsync(leagueIdOrSlug, filter, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Leagues League Id or Slug Matches Upcoming

List upcoming matches for the given league

```java
CompletableFuture<List<Match>> getLeaguesLeagueIdOrSlugMatchesUpcomingAsync(
    final LeagueIDOrSlug leagueIdOrSlug,
    final FilterOverMatches filter,
    final SearchOverMatches search,
    final List<SortOverMatchEnum> sort,
    final RangeOverMatches range,
    final GetLeaguesLeagueIdOrSlugMatchesUpcomingPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `leagueIdOrSlug` | [`LeagueIDOrSlug`](../../doc/models/containers/league-id-or-slug.md) | Template, Required | A league ID or slug |
| `filter` | [`FilterOverMatches`](../../doc/models/filter-over-matches.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverMatches`](../../doc/models/search-over-matches.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverMatchEnum>`](../../doc/models/sort-over-match-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverMatches`](../../doc/models/range-over-matches.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetLeaguesLeagueIdOrSlugMatchesUpcomingPage`](../../doc/models/containers/get-leagues-league-id-or-slug-matches-upcoming-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Match>`](../../doc/models/match.md)

## Example Usage

```java
LeagueIDOrSlug leagueIdOrSlug = LeagueIDOrSlug.fromNumber(
    250
);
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

GetLeaguesLeagueIdOrSlugMatchesUpcomingPage page = GetLeaguesLeagueIdOrSlugMatchesUpcomingPage.fromNumber(
    1
);
Integer perPage = 5;

leaguesController.getLeaguesLeagueIdOrSlugMatchesUpcomingAsync(leagueIdOrSlug, filter, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Leagues League Id or Slug Series

List series for the given league

```java
CompletableFuture<List<Serie>> getLeaguesLeagueIdOrSlugSeriesAsync(
    final LeagueIDOrSlug leagueIdOrSlug,
    final FilterOverSeries filter,
    final SearchOverSeries search,
    final List<SortOverSeriesEnum> sort,
    final RangeOverSeries range,
    final GetLeaguesLeagueIdOrSlugSeriesPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `leagueIdOrSlug` | [`LeagueIDOrSlug`](../../doc/models/containers/league-id-or-slug.md) | Template, Required | A league ID or slug |
| `filter` | [`FilterOverSeries`](../../doc/models/filter-over-series.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverSeries`](../../doc/models/search-over-series.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverSeriesEnum>`](../../doc/models/sort-over-series-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverSeries`](../../doc/models/range-over-series.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetLeaguesLeagueIdOrSlugSeriesPage`](../../doc/models/containers/get-leagues-league-id-or-slug-series-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Serie>`](../../doc/models/serie.md)

## Example Usage

```java
LeagueIDOrSlug leagueIdOrSlug = LeagueIDOrSlug.fromNumber(
    250
);
SearchOverSeries search = new SearchOverSeries.Builder()
    .slug("lck")
    .build();

List<SortOverSeriesEnum> sort = Arrays.asList(
    SortOverSeriesEnum.YEAR,
    SortOverSeriesEnum.ENUM_MODIFIED_AT
);

RangeOverSeries range = new RangeOverSeries.Builder()
    .beginAt(Arrays.asList(
        DateTimeHelper.fromRfc8601DateTime("2019-04-08T17:00:00Z"),
        DateTimeHelper.fromRfc8601DateTime("2019-10-08T22:00:00Z")
    ))
    .build();

GetLeaguesLeagueIdOrSlugSeriesPage page = GetLeaguesLeagueIdOrSlugSeriesPage.fromNumber(
    1
);
Integer perPage = 5;

leaguesController.getLeaguesLeagueIdOrSlugSeriesAsync(leagueIdOrSlug, null, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Leagues League Id or Slug Tournaments

List tournaments of the given league

```java
CompletableFuture<List<ShortTournament>> getLeaguesLeagueIdOrSlugTournamentsAsync(
    final LeagueIDOrSlug leagueIdOrSlug,
    final FilterOverShortTournaments filter,
    final SearchOverShortTournaments search,
    final List<SortOverShortTournamentEnum> sort,
    final RangeOverShortTournaments range,
    final GetLeaguesLeagueIdOrSlugTournamentsPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `leagueIdOrSlug` | [`LeagueIDOrSlug`](../../doc/models/containers/league-id-or-slug.md) | Template, Required | A league ID or slug |
| `filter` | [`FilterOverShortTournaments`](../../doc/models/filter-over-short-tournaments.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverShortTournaments`](../../doc/models/search-over-short-tournaments.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverShortTournamentEnum>`](../../doc/models/sort-over-short-tournament-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverShortTournaments`](../../doc/models/range-over-short-tournaments.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetLeaguesLeagueIdOrSlugTournamentsPage`](../../doc/models/containers/get-leagues-league-id-or-slug-tournaments-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<ShortTournament>`](../../doc/models/short-tournament.md)

## Example Usage

```java
LeagueIDOrSlug leagueIdOrSlug = LeagueIDOrSlug.fromNumber(
    250
);
SearchOverShortTournaments search = new SearchOverShortTournaments.Builder()
    .name("group")
    .build();

List<SortOverShortTournamentEnum> sort = Arrays.asList(
    SortOverShortTournamentEnum.SERIE_ID,
    SortOverShortTournamentEnum.ENUM_BEGIN_AT
);

RangeOverShortTournaments range = new RangeOverShortTournaments.Builder()
    .beginAt(Arrays.asList(
        DateTimeHelper.fromRfc8601DateTime("2019-04-08T17:00:00Z"),
        DateTimeHelper.fromRfc8601DateTime("2019-10-08T22:00:00Z")
    ))
    .build();

GetLeaguesLeagueIdOrSlugTournamentsPage page = GetLeaguesLeagueIdOrSlugTournamentsPage.fromNumber(
    1
);
Integer perPage = 5;

leaguesController.getLeaguesLeagueIdOrSlugTournamentsAsync(leagueIdOrSlug, null, search, sort, range, page, perPage).thenAccept(result -> {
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

