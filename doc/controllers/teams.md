# Teams

```java
TeamsController teamsController = client.getTeamsController();
```

## Class Name

`TeamsController`

## Methods

* [Get Teams](../../doc/controllers/teams.md#get-teams)
* [Get Teams Team Id or Slug](../../doc/controllers/teams.md#get-teams-team-id-or-slug)
* [Get Teams Team Id or Slug Leagues](../../doc/controllers/teams.md#get-teams-team-id-or-slug-leagues)
* [Get Teams Team Id or Slug Matches](../../doc/controllers/teams.md#get-teams-team-id-or-slug-matches)
* [Get Teams Team Id or Slug Series](../../doc/controllers/teams.md#get-teams-team-id-or-slug-series)
* [Get Teams Team Id or Slug Tournaments](../../doc/controllers/teams.md#get-teams-team-id-or-slug-tournaments)


# Get Teams

List teams

```java
CompletableFuture<List<Team>> getTeamsAsync(
    final FilterOverTeams filter,
    final SearchOverTeams search,
    final List<SortOverTeamEnum> sort,
    final RangeOverTeams range,
    final GetTeamsPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `filter` | [`FilterOverTeams`](../../doc/models/filter-over-teams.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverTeams`](../../doc/models/search-over-teams.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverTeamEnum>`](../../doc/models/sort-over-team-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverTeams`](../../doc/models/range-over-teams.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetTeamsPage`](../../doc/models/containers/get-teams-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Team>`](../../doc/models/team.md)

## Example Usage

```java
SearchOverTeams search = new SearchOverTeams.Builder()
    .name("vitality")
    .build();

List<SortOverTeamEnum> sort = Arrays.asList(
    SortOverTeamEnum.NAME
);

RangeOverTeams range = new RangeOverTeams.Builder()
    .name(Arrays.asList(
        "vitality",
        "vultur"
    ))
    .build();

GetTeamsPage page = GetTeamsPage.fromNumber(
    1
);
Integer perPage = 5;

teamsController.getTeamsAsync(null, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Teams Team Id or Slug

Get a single team by ID or by slug

```java
CompletableFuture<Team> getTeamsTeamIdOrSlugAsync(
    final TeamIDOrSlug teamIdOrSlug)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `teamIdOrSlug` | [`TeamIDOrSlug`](../../doc/models/containers/team-id-or-slug.md) | Template, Required | A team ID or slug |

## Response Type

[`Team`](../../doc/models/team.md)

## Example Usage

```java
TeamIDOrSlug teamIdOrSlug = TeamIDOrSlug.fromNumber(
    40
);

teamsController.getTeamsTeamIdOrSlugAsync(teamIdOrSlug).thenAccept(result -> {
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


# Get Teams Team Id or Slug Leagues

List leagues in which the given team was part of

```java
CompletableFuture<List<League>> getTeamsTeamIdOrSlugLeaguesAsync(
    final TeamIDOrSlug teamIdOrSlug,
    final SearchOverLeagues search,
    final List<SortOverLeagueEnum> sort,
    final RangeOverLeagues range,
    final FilterOverLeagues filter,
    final GetTeamsTeamIdOrSlugLeaguesPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `teamIdOrSlug` | [`TeamIDOrSlug`](../../doc/models/containers/team-id-or-slug.md) | Template, Required | A team ID or slug |
| `search` | [`SearchOverLeagues`](../../doc/models/search-over-leagues.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverLeagueEnum>`](../../doc/models/sort-over-league-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverLeagues`](../../doc/models/range-over-leagues.md) | Query, Optional | Options to select results within ranges |
| `filter` | [`FilterOverLeagues`](../../doc/models/filter-over-leagues.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `page` | [`GetTeamsTeamIdOrSlugLeaguesPage`](../../doc/models/containers/get-teams-team-id-or-slug-leagues-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<League>`](../../doc/models/league.md)

## Example Usage

```java
TeamIDOrSlug teamIdOrSlug = TeamIDOrSlug.fromNumber(
    40
);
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

GetTeamsTeamIdOrSlugLeaguesPage page = GetTeamsTeamIdOrSlugLeaguesPage.fromNumber(
    1
);
Integer perPage = 5;

teamsController.getTeamsTeamIdOrSlugLeaguesAsync(teamIdOrSlug, search, sort, range, null, page, perPage).thenAccept(result -> {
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


# Get Teams Team Id or Slug Matches

List matches for the given team

```java
CompletableFuture<List<Match>> getTeamsTeamIdOrSlugMatchesAsync(
    final TeamIDOrSlug teamIdOrSlug,
    final FilterOverMatches filter,
    final SearchOverMatches search,
    final List<SortOverMatchEnum> sort,
    final RangeOverMatches range,
    final GetTeamsTeamIdOrSlugMatchesPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `teamIdOrSlug` | [`TeamIDOrSlug`](../../doc/models/containers/team-id-or-slug.md) | Template, Required | A team ID or slug |
| `filter` | [`FilterOverMatches`](../../doc/models/filter-over-matches.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverMatches`](../../doc/models/search-over-matches.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverMatchEnum>`](../../doc/models/sort-over-match-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverMatches`](../../doc/models/range-over-matches.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetTeamsTeamIdOrSlugMatchesPage`](../../doc/models/containers/get-teams-team-id-or-slug-matches-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Match>`](../../doc/models/match.md)

## Example Usage

```java
TeamIDOrSlug teamIdOrSlug = TeamIDOrSlug.fromNumber(
    40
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

GetTeamsTeamIdOrSlugMatchesPage page = GetTeamsTeamIdOrSlugMatchesPage.fromNumber(
    1
);
Integer perPage = 5;

teamsController.getTeamsTeamIdOrSlugMatchesAsync(teamIdOrSlug, filter, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Teams Team Id or Slug Series

List series in which the given team was part of

```java
CompletableFuture<List<Serie>> getTeamsTeamIdOrSlugSeriesAsync(
    final TeamIDOrSlug teamIdOrSlug,
    final FilterOverSeries filter,
    final SearchOverSeries search,
    final List<SortOverSeriesEnum> sort,
    final RangeOverSeries range,
    final GetTeamsTeamIdOrSlugSeriesPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `teamIdOrSlug` | [`TeamIDOrSlug`](../../doc/models/containers/team-id-or-slug.md) | Template, Required | A team ID or slug |
| `filter` | [`FilterOverSeries`](../../doc/models/filter-over-series.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverSeries`](../../doc/models/search-over-series.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverSeriesEnum>`](../../doc/models/sort-over-series-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverSeries`](../../doc/models/range-over-series.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetTeamsTeamIdOrSlugSeriesPage`](../../doc/models/containers/get-teams-team-id-or-slug-series-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Serie>`](../../doc/models/serie.md)

## Example Usage

```java
TeamIDOrSlug teamIdOrSlug = TeamIDOrSlug.fromNumber(
    40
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

GetTeamsTeamIdOrSlugSeriesPage page = GetTeamsTeamIdOrSlugSeriesPage.fromNumber(
    1
);
Integer perPage = 5;

teamsController.getTeamsTeamIdOrSlugSeriesAsync(teamIdOrSlug, null, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Teams Team Id or Slug Tournaments

List tournaments in which the given team was part of

```java
CompletableFuture<List<ShortTournament>> getTeamsTeamIdOrSlugTournamentsAsync(
    final TeamIDOrSlug teamIdOrSlug,
    final FilterOverShortTournaments filter,
    final SearchOverShortTournaments search,
    final List<SortOverShortTournamentEnum> sort,
    final RangeOverShortTournaments range,
    final GetTeamsTeamIdOrSlugTournamentsPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `teamIdOrSlug` | [`TeamIDOrSlug`](../../doc/models/containers/team-id-or-slug.md) | Template, Required | A team ID or slug |
| `filter` | [`FilterOverShortTournaments`](../../doc/models/filter-over-short-tournaments.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverShortTournaments`](../../doc/models/search-over-short-tournaments.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverShortTournamentEnum>`](../../doc/models/sort-over-short-tournament-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverShortTournaments`](../../doc/models/range-over-short-tournaments.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetTeamsTeamIdOrSlugTournamentsPage`](../../doc/models/containers/get-teams-team-id-or-slug-tournaments-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<ShortTournament>`](../../doc/models/short-tournament.md)

## Example Usage

```java
TeamIDOrSlug teamIdOrSlug = TeamIDOrSlug.fromNumber(
    40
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

GetTeamsTeamIdOrSlugTournamentsPage page = GetTeamsTeamIdOrSlugTournamentsPage.fromNumber(
    1
);
Integer perPage = 5;

teamsController.getTeamsTeamIdOrSlugTournamentsAsync(teamIdOrSlug, null, search, sort, range, page, perPage).thenAccept(result -> {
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

