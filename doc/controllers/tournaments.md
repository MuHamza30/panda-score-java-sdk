# Tournaments

```java
TournamentsController tournamentsController = client.getTournamentsController();
```

## Class Name

`TournamentsController`

## Methods

* [Get Tournaments](../../doc/controllers/tournaments.md#get-tournaments)
* [Get Tournaments Past](../../doc/controllers/tournaments.md#get-tournaments-past)
* [Get Tournaments Running](../../doc/controllers/tournaments.md#get-tournaments-running)
* [Get Tournaments Upcoming](../../doc/controllers/tournaments.md#get-tournaments-upcoming)
* [Get Tournaments Tournament Id or Slug](../../doc/controllers/tournaments.md#get-tournaments-tournament-id-or-slug)
* [Get Tournaments Tournament Id or Slug Brackets](../../doc/controllers/tournaments.md#get-tournaments-tournament-id-or-slug-brackets)
* [Get Tournaments Tournament Id or Slug Matches](../../doc/controllers/tournaments.md#get-tournaments-tournament-id-or-slug-matches)
* [Get Tournaments Tournament Id or Slug Players](../../doc/controllers/tournaments.md#get-tournaments-tournament-id-or-slug-players)
* [Get Tournaments Tournament Id or Slug Rosters](../../doc/controllers/tournaments.md#get-tournaments-tournament-id-or-slug-rosters)
* [Get Tournaments Tournament Id or Slug Standings](../../doc/controllers/tournaments.md#get-tournaments-tournament-id-or-slug-standings)
* [Get Tournaments Tournament Id or Slug Teams](../../doc/controllers/tournaments.md#get-tournaments-tournament-id-or-slug-teams)


# Get Tournaments

List tournaments

```java
CompletableFuture<List<ShortTournament>> getTournamentsAsync(
    final FilterOverShortTournaments filter,
    final SearchOverShortTournaments search,
    final List<SortOverShortTournamentEnum> sort,
    final RangeOverShortTournaments range,
    final GetTournamentsPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `filter` | [`FilterOverShortTournaments`](../../doc/models/filter-over-short-tournaments.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverShortTournaments`](../../doc/models/search-over-short-tournaments.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverShortTournamentEnum>`](../../doc/models/sort-over-short-tournament-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverShortTournaments`](../../doc/models/range-over-short-tournaments.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetTournamentsPage`](../../doc/models/containers/get-tournaments-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<ShortTournament>`](../../doc/models/short-tournament.md)

## Example Usage

```java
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

GetTournamentsPage page = GetTournamentsPage.fromNumber(
    1
);
Integer perPage = 5;

tournamentsController.getTournamentsAsync(null, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Tournaments Past

List past tournaments

```java
CompletableFuture<List<ShortTournament>> getTournamentsPastAsync(
    final FilterOverShortTournaments filter,
    final SearchOverShortTournaments search,
    final List<SortOverShortTournamentEnum> sort,
    final RangeOverShortTournaments range,
    final GetTournamentsPastPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `filter` | [`FilterOverShortTournaments`](../../doc/models/filter-over-short-tournaments.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverShortTournaments`](../../doc/models/search-over-short-tournaments.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverShortTournamentEnum>`](../../doc/models/sort-over-short-tournament-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverShortTournaments`](../../doc/models/range-over-short-tournaments.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetTournamentsPastPage`](../../doc/models/containers/get-tournaments-past-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<ShortTournament>`](../../doc/models/short-tournament.md)

## Example Usage

```java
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

GetTournamentsPastPage page = GetTournamentsPastPage.fromNumber(
    1
);
Integer perPage = 5;

tournamentsController.getTournamentsPastAsync(null, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Tournaments Running

List currently running tournaments

```java
CompletableFuture<List<ShortTournament>> getTournamentsRunningAsync(
    final FilterOverShortTournaments filter,
    final SearchOverShortTournaments search,
    final List<SortOverShortTournamentEnum> sort,
    final RangeOverShortTournaments range,
    final GetTournamentsRunningPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `filter` | [`FilterOverShortTournaments`](../../doc/models/filter-over-short-tournaments.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverShortTournaments`](../../doc/models/search-over-short-tournaments.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverShortTournamentEnum>`](../../doc/models/sort-over-short-tournament-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverShortTournaments`](../../doc/models/range-over-short-tournaments.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetTournamentsRunningPage`](../../doc/models/containers/get-tournaments-running-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<ShortTournament>`](../../doc/models/short-tournament.md)

## Example Usage

```java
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

GetTournamentsRunningPage page = GetTournamentsRunningPage.fromNumber(
    1
);
Integer perPage = 5;

tournamentsController.getTournamentsRunningAsync(null, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Tournaments Upcoming

List upcoming tournaments

```java
CompletableFuture<List<ShortTournament>> getTournamentsUpcomingAsync(
    final FilterOverShortTournaments filter,
    final SearchOverShortTournaments search,
    final List<SortOverShortTournamentEnum> sort,
    final RangeOverShortTournaments range,
    final GetTournamentsUpcomingPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `filter` | [`FilterOverShortTournaments`](../../doc/models/filter-over-short-tournaments.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverShortTournaments`](../../doc/models/search-over-short-tournaments.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverShortTournamentEnum>`](../../doc/models/sort-over-short-tournament-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverShortTournaments`](../../doc/models/range-over-short-tournaments.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetTournamentsUpcomingPage`](../../doc/models/containers/get-tournaments-upcoming-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<ShortTournament>`](../../doc/models/short-tournament.md)

## Example Usage

```java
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

GetTournamentsUpcomingPage page = GetTournamentsUpcomingPage.fromNumber(
    1
);
Integer perPage = 5;

tournamentsController.getTournamentsUpcomingAsync(null, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Tournaments Tournament Id or Slug

Get a single tournament by ID or by slug

```java
CompletableFuture<Tournament> getTournamentsTournamentIdOrSlugAsync(
    final TournamentIDOrSlug tournamentIdOrSlug)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tournamentIdOrSlug` | [`TournamentIDOrSlug`](../../doc/models/containers/tournament-id-or-slug.md) | Template, Required | A tournament ID or slug |

## Response Type

[`Tournament`](../../doc/models/tournament.md)

## Example Usage

```java
TournamentIDOrSlug tournamentIdOrSlug = TournamentIDOrSlug.fromNumber(
    246
);

tournamentsController.getTournamentsTournamentIdOrSlugAsync(tournamentIdOrSlug).thenAccept(result -> {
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


# Get Tournaments Tournament Id or Slug Brackets

Get the brackets of the given tournament

```java
CompletableFuture<List<Bracket>> getTournamentsTournamentIdOrSlugBracketsAsync(
    final TournamentIDOrSlug tournamentIdOrSlug,
    final FilterOverBrackets filter,
    final RangeOverBrackets range,
    final List<SortOverBracketEnum> sort,
    final SearchOverBrackets search,
    final GetTournamentsTournamentIdOrSlugBracketsPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tournamentIdOrSlug` | [`TournamentIDOrSlug`](../../doc/models/containers/tournament-id-or-slug.md) | Template, Required | A tournament ID or slug |
| `filter` | [`FilterOverBrackets`](../../doc/models/filter-over-brackets.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `range` | [`RangeOverBrackets`](../../doc/models/range-over-brackets.md) | Query, Optional | Options to select results within ranges |
| `sort` | [`List<SortOverBracketEnum>`](../../doc/models/sort-over-bracket-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `search` | [`SearchOverBrackets`](../../doc/models/search-over-brackets.md) | Query, Optional | Options to search results |
| `page` | [`GetTournamentsTournamentIdOrSlugBracketsPage`](../../doc/models/containers/get-tournaments-tournament-id-or-slug-brackets-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Bracket>`](../../doc/models/bracket.md)

## Example Usage

```java
TournamentIDOrSlug tournamentIdOrSlug = TournamentIDOrSlug.fromNumber(
    246
);
GetTournamentsTournamentIdOrSlugBracketsPage page = GetTournamentsTournamentIdOrSlugBracketsPage.fromNumber(
    1
);
Integer perPage = 5;

tournamentsController.getTournamentsTournamentIdOrSlugBracketsAsync(tournamentIdOrSlug, null, null, null, null, page, perPage).thenAccept(result -> {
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


# Get Tournaments Tournament Id or Slug Matches

List matches for the given tournament

```java
CompletableFuture<List<Match>> getTournamentsTournamentIdOrSlugMatchesAsync(
    final TournamentIDOrSlug tournamentIdOrSlug,
    final FilterOverMatches filter,
    final SearchOverMatches search,
    final List<SortOverMatchEnum> sort,
    final RangeOverMatches range,
    final GetTournamentsTournamentIdOrSlugMatchesPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tournamentIdOrSlug` | [`TournamentIDOrSlug`](../../doc/models/containers/tournament-id-or-slug.md) | Template, Required | A tournament ID or slug |
| `filter` | [`FilterOverMatches`](../../doc/models/filter-over-matches.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverMatches`](../../doc/models/search-over-matches.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverMatchEnum>`](../../doc/models/sort-over-match-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverMatches`](../../doc/models/range-over-matches.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetTournamentsTournamentIdOrSlugMatchesPage`](../../doc/models/containers/get-tournaments-tournament-id-or-slug-matches-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Match>`](../../doc/models/match.md)

## Example Usage

```java
TournamentIDOrSlug tournamentIdOrSlug = TournamentIDOrSlug.fromNumber(
    246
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

GetTournamentsTournamentIdOrSlugMatchesPage page = GetTournamentsTournamentIdOrSlugMatchesPage.fromNumber(
    1
);
Integer perPage = 5;

tournamentsController.getTournamentsTournamentIdOrSlugMatchesAsync(tournamentIdOrSlug, filter, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Tournaments Tournament Id or Slug Players

List players for the given tournament

```java
CompletableFuture<List<Player>> getTournamentsTournamentIdOrSlugPlayersAsync(
    final String tournamentIdOrSlug,
    final FilterOverPlayers filter,
    final SearchOverPlayers search,
    final List<SortOverPlayerEnum> sort,
    final RangeOverPlayers range,
    final GetTournamentsTournamentIdOrSlugPlayersPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tournamentIdOrSlug` | `String` | Template, Required | Automatically added |
| `filter` | [`FilterOverPlayers`](../../doc/models/filter-over-players.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverPlayers`](../../doc/models/search-over-players.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverPlayerEnum>`](../../doc/models/sort-over-player-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverPlayers`](../../doc/models/range-over-players.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetTournamentsTournamentIdOrSlugPlayersPage`](../../doc/models/containers/get-tournaments-tournament-id-or-slug-players-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Player>`](../../doc/models/player.md)

## Example Usage

```java
String tournamentIdOrSlug = "tournament_id_or_slug0";
SearchOverPlayers search = new SearchOverPlayers.Builder()
    .role("tank")
    .build();

List<SortOverPlayerEnum> sort = Arrays.asList(
    SortOverPlayerEnum.LAST_NAME
);

RangeOverPlayers range = new RangeOverPlayers.Builder()
    .name(Arrays.asList(
        "f",
        "i"
    ))
    .build();

GetTournamentsTournamentIdOrSlugPlayersPage page = GetTournamentsTournamentIdOrSlugPlayersPage.fromNumber(
    1
);
Integer perPage = 5;

tournamentsController.getTournamentsTournamentIdOrSlugPlayersAsync(tournamentIdOrSlug, null, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Tournaments Tournament Id or Slug Rosters

List participants (player or team) for a given tournament.

```java
CompletableFuture<TournamentRosters> getTournamentsTournamentIdOrSlugRostersAsync(
    final TournamentIDOrSlug tournamentIdOrSlug)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tournamentIdOrSlug` | [`TournamentIDOrSlug`](../../doc/models/containers/tournament-id-or-slug.md) | Template, Required | A tournament ID or slug |

## Response Type

[`TournamentRosters`](../../doc/models/containers/tournament-rosters.md)

## Example Usage

```java
TournamentIDOrSlug tournamentIdOrSlug = TournamentIDOrSlug.fromNumber(
    246
);

tournamentsController.getTournamentsTournamentIdOrSlugRostersAsync(tournamentIdOrSlug).thenAccept(result -> {
    // TODO success callback handler
    result.match(new TournamentRosters.Cases<Void>() {
        @Override
        public Void tournamentTeamRosters(TournamentTeamRosters tournamentTeamRosters) {
            System.out.println(tournamentTeamRosters);
            return null;
        }

        @Override
        public Void tournamentPlayerRosters(TournamentPlayerRosters tournamentPlayerRosters) {
            System.out.println(tournamentPlayerRosters);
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


# Get Tournaments Tournament Id or Slug Standings

Get the current standings for a given tournament

```java
CompletableFuture<List<Standing>> getTournamentsTournamentIdOrSlugStandingsAsync(
    final TournamentIDOrSlug tournamentIdOrSlug,
    final GetTournamentsTournamentIdOrSlugStandingsPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tournamentIdOrSlug` | [`TournamentIDOrSlug`](../../doc/models/containers/tournament-id-or-slug.md) | Template, Required | A tournament ID or slug |
| `page` | [`GetTournamentsTournamentIdOrSlugStandingsPage`](../../doc/models/containers/get-tournaments-tournament-id-or-slug-standings-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Standing>`](../../doc/models/containers/standing.md)

## Example Usage

```java
TournamentIDOrSlug tournamentIdOrSlug = TournamentIDOrSlug.fromNumber(
    246
);
GetTournamentsTournamentIdOrSlugStandingsPage page = GetTournamentsTournamentIdOrSlugStandingsPage.fromNumber(
    1
);
Integer perPage = 5;

tournamentsController.getTournamentsTournamentIdOrSlugStandingsAsync(tournamentIdOrSlug, page, perPage).thenAccept(result -> {
    // TODO success callback handler
    result.forEach(i -> i.match(new Standing.Cases<Void>() {
        @Override
        public Void bracketStanding(BracketStanding bracketStanding) {
            System.out.println(bracketStanding);
            return null;
        }

        @Override
        public Void groupStanding(GroupStanding groupStanding) {
            System.out.println(groupStanding);
            return null;
        }
    }));
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response

```
[
  {
    "last_match": {
      "begin_at": "2018-09-12T08:42:55Z",
      "detailed_stats": true,
      "draw": false,
      "end_at": "2018-09-12T13:07:55Z",
      "forfeit": false,
      "game_advantage": null,
      "id": 53995,
      "live": {
        "opens_at": "2018-09-12T08:27:55Z",
        "supported": true,
        "url": "wss://live.dev.pandascore.co/matches/53995"
      },
      "live_embed_url": null,
      "match_type": "best_of",
      "modified_at": "2020-11-05T06:49:45Z",
      "name": "RW vs JDG",
      "number_of_games": 5,
      "official_stream_url": null,
      "original_scheduled_at": "2018-09-12T08:42:55Z",
      "rescheduled": false,
      "scheduled_at": "2018-09-12T08:00:00Z",
      "slug": "rogue-warriors-vs-jd-gaming-2018-09-12",
      "status": "finished",
      "streams": {
        "english": {
          "embed_url": null,
          "raw_url": null
        },
        "official": {
          "embed_url": null,
          "raw_url": null
        },
        "russian": {
          "embed_url": null,
          "raw_url": null
        }
      },
      "streams_list": [],
      "tournament_id": 1590,
      "winner_id": null
    },
    "rank": 1,
    "team": {
      "acronym": "JDG",
      "id": 318,
      "image_url": "https://cdn.dev.pandascore.co/images/team/image/318/qg-reapers.png",
      "location": "CN",
      "modified_at": "2021-04-01T06:00:28Z",
      "name": "JD Gaming",
      "slug": "qg-reapers"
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


# Get Tournaments Tournament Id or Slug Teams

List teams for the given tournament

```java
CompletableFuture<List<Team>> getTournamentsTournamentIdOrSlugTeamsAsync(
    final TournamentIDOrSlug tournamentIdOrSlug,
    final FilterOverTeams filter,
    final SearchOverTeams search,
    final List<SortOverTeamEnum> sort,
    final RangeOverTeams range,
    final GetTournamentsTournamentIdOrSlugTeamsPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tournamentIdOrSlug` | [`TournamentIDOrSlug`](../../doc/models/containers/tournament-id-or-slug.md) | Template, Required | A tournament ID or slug |
| `filter` | [`FilterOverTeams`](../../doc/models/filter-over-teams.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverTeams`](../../doc/models/search-over-teams.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverTeamEnum>`](../../doc/models/sort-over-team-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverTeams`](../../doc/models/range-over-teams.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetTournamentsTournamentIdOrSlugTeamsPage`](../../doc/models/containers/get-tournaments-tournament-id-or-slug-teams-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Team>`](../../doc/models/team.md)

## Example Usage

```java
TournamentIDOrSlug tournamentIdOrSlug = TournamentIDOrSlug.fromNumber(
    246
);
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

GetTournamentsTournamentIdOrSlugTeamsPage page = GetTournamentsTournamentIdOrSlugTeamsPage.fromNumber(
    1
);
Integer perPage = 5;

tournamentsController.getTournamentsTournamentIdOrSlugTeamsAsync(tournamentIdOrSlug, null, search, sort, range, page, perPage).thenAccept(result -> {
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

