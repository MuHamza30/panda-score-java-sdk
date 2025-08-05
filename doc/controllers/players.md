# Players

```java
PlayersController playersController = client.getPlayersController();
```

## Class Name

`PlayersController`

## Methods

* [Get Players](../../doc/controllers/players.md#get-players)
* [Get Players Player Id or Slug](../../doc/controllers/players.md#get-players-player-id-or-slug)
* [Get Players Player Id or Slug Matches](../../doc/controllers/players.md#get-players-player-id-or-slug-matches)


# Get Players

List players

```java
CompletableFuture<List<Player>> getPlayersAsync(
    final FilterOverPlayers filter,
    final SearchOverPlayers search,
    final List<SortOverPlayerEnum> sort,
    final RangeOverPlayers range,
    final GetPlayersPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `filter` | [`FilterOverPlayers`](../../doc/models/filter-over-players.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverPlayers`](../../doc/models/search-over-players.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverPlayerEnum>`](../../doc/models/sort-over-player-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverPlayers`](../../doc/models/range-over-players.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetPlayersPage`](../../doc/models/containers/get-players-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Player>`](../../doc/models/player.md)

## Example Usage

```java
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

GetPlayersPage page = GetPlayersPage.fromNumber(
    1
);
Integer perPage = 5;

playersController.getPlayersAsync(null, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Players Player Id or Slug

Get a single player by ID or by slug

```java
CompletableFuture<Player> getPlayersPlayerIdOrSlugAsync(
    final PlayerIDOrSlug playerIdOrSlug)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `playerIdOrSlug` | [`PlayerIDOrSlug`](../../doc/models/containers/player-id-or-slug.md) | Template, Required | A player ID or slug |

## Response Type

[`Player`](../../doc/models/player.md)

## Example Usage

```java
PlayerIDOrSlug playerIdOrSlug = PlayerIDOrSlug.fromNumber(
    134
);

playersController.getPlayersPlayerIdOrSlugAsync(playerIdOrSlug).thenAccept(result -> {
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


# Get Players Player Id or Slug Matches

List matches for the given player. Only matches with detailed stats. Available with the plan _Historical data_.

```java
CompletableFuture<List<Match>> getPlayersPlayerIdOrSlugMatchesAsync(
    final PlayerIDOrSlug playerIdOrSlug,
    final FilterOverMatches filter,
    final SearchOverMatches search,
    final List<SortOverMatchEnum> sort,
    final RangeOverMatches range,
    final GetPlayersPlayerIdOrSlugMatchesPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `playerIdOrSlug` | [`PlayerIDOrSlug`](../../doc/models/containers/player-id-or-slug.md) | Template, Required | A player ID or slug |
| `filter` | [`FilterOverMatches`](../../doc/models/filter-over-matches.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverMatches`](../../doc/models/search-over-matches.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverMatchEnum>`](../../doc/models/sort-over-match-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverMatches`](../../doc/models/range-over-matches.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetPlayersPlayerIdOrSlugMatchesPage`](../../doc/models/containers/get-players-player-id-or-slug-matches-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Match>`](../../doc/models/match.md)

## Example Usage

```java
PlayerIDOrSlug playerIdOrSlug = PlayerIDOrSlug.fromNumber(
    134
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

GetPlayersPlayerIdOrSlugMatchesPage page = GetPlayersPlayerIdOrSlugMatchesPage.fromNumber(
    1
);
Integer perPage = 5;

playersController.getPlayersPlayerIdOrSlugMatchesAsync(playerIdOrSlug, filter, search, sort, range, page, perPage).thenAccept(result -> {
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

