# Videogames

```java
VideogamesController videogamesController = client.getVideogamesController();
```

## Class Name

`VideogamesController`

## Methods

* [Get Videogames](../../doc/controllers/videogames.md#get-videogames)
* [Get Videogames Videogame Id or Slug](../../doc/controllers/videogames.md#get-videogames-videogame-id-or-slug)
* [Get Videogames Videogame Id or Slug Leagues](../../doc/controllers/videogames.md#get-videogames-videogame-id-or-slug-leagues)
* [Get Videogames Videogame Id or Slug Series](../../doc/controllers/videogames.md#get-videogames-videogame-id-or-slug-series)
* [Get Videogames Videogame Id or Slug Tournaments](../../doc/controllers/videogames.md#get-videogames-videogame-id-or-slug-tournaments)
* [Get Videogames Videogame Id or Slug Versions](../../doc/controllers/videogames.md#get-videogames-videogame-id-or-slug-versions)


# Get Videogames

List videogames

```java
CompletableFuture<List<Videogame>> getVideogamesAsync(
    final GetVideogamesPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | [`GetVideogamesPage`](../../doc/models/containers/get-videogames-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Videogame>`](../../doc/models/containers/videogame.md)

## Example Usage

```java
GetVideogamesPage page = GetVideogamesPage.fromNumber(
    1
);
Integer perPage = 5;

videogamesController.getVideogamesAsync(page, perPage).thenAccept(result -> {
    // TODO success callback handler
    result.forEach(i -> i.match(new Videogame.Cases<Void>() {
        @Override
        public Void videogameLoL(VideogameLoL videogameLoL) {
            System.out.println(videogameLoL);
            return null;
        }

        @Override
        public Void videogameCSGO(VideogameCSGO videogameCSGO) {
            System.out.println(videogameCSGO);
            return null;
        }

        @Override
        public Void videogameDota2(VideogameDota2 videogameDota2) {
            System.out.println(videogameDota2);
            return null;
        }

        @Override
        public Void videogameOverwatch(VideogameOverwatch videogameOverwatch) {
            System.out.println(videogameOverwatch);
            return null;
        }

        @Override
        public Void videogamePUBG(VideogamePUBG videogamePUBG) {
            System.out.println(videogamePUBG);
            return null;
        }

        @Override
        public Void videogameRocketLeague(VideogameRocketLeague videogameRocketLeague) {
            System.out.println(videogameRocketLeague);
            return null;
        }

        @Override
        public Void videogameCodmw(VideogameCodmw videogameCodmw) {
            System.out.println(videogameCodmw);
            return null;
        }

        @Override
        public Void videogameR6siege(VideogameR6siege videogameR6siege) {
            System.out.println(videogameR6siege);
            return null;
        }

        @Override
        public Void videogameFifa(VideogameFifa videogameFifa) {
            System.out.println(videogameFifa);
            return null;
        }

        @Override
        public Void videogameValorant(VideogameValorant videogameValorant) {
            System.out.println(videogameValorant);
            return null;
        }
    }));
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


# Get Videogames Videogame Id or Slug

Get a single videogame by ID or by slug

```java
CompletableFuture<Videogame> getVideogamesVideogameIdOrSlugAsync(
    final VideogameIDOrSlug videogameIdOrSlug)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `videogameIdOrSlug` | [`VideogameIDOrSlug`](../../doc/models/containers/videogame-id-or-slug.md) | Template, Required | A videogame ID or slug |

## Response Type

[`Videogame`](../../doc/models/containers/videogame.md)

## Example Usage

```java
VideogameIDOrSlug videogameIdOrSlug = VideogameIDOrSlug.fromVideogameID(
    VideogameIDEnum.ENUM_4
);

videogamesController.getVideogamesVideogameIdOrSlugAsync(videogameIdOrSlug).thenAccept(result -> {
    // TODO success callback handler
    result.match(new Videogame.Cases<Void>() {
        @Override
        public Void videogameLoL(VideogameLoL videogameLoL) {
            System.out.println(videogameLoL);
            return null;
        }

        @Override
        public Void videogameCSGO(VideogameCSGO videogameCSGO) {
            System.out.println(videogameCSGO);
            return null;
        }

        @Override
        public Void videogameDota2(VideogameDota2 videogameDota2) {
            System.out.println(videogameDota2);
            return null;
        }

        @Override
        public Void videogameOverwatch(VideogameOverwatch videogameOverwatch) {
            System.out.println(videogameOverwatch);
            return null;
        }

        @Override
        public Void videogamePUBG(VideogamePUBG videogamePUBG) {
            System.out.println(videogamePUBG);
            return null;
        }

        @Override
        public Void videogameRocketLeague(VideogameRocketLeague videogameRocketLeague) {
            System.out.println(videogameRocketLeague);
            return null;
        }

        @Override
        public Void videogameCodmw(VideogameCodmw videogameCodmw) {
            System.out.println(videogameCodmw);
            return null;
        }

        @Override
        public Void videogameR6siege(VideogameR6siege videogameR6siege) {
            System.out.println(videogameR6siege);
            return null;
        }

        @Override
        public Void videogameFifa(VideogameFifa videogameFifa) {
            System.out.println(videogameFifa);
            return null;
        }

        @Override
        public Void videogameValorant(VideogameValorant videogameValorant) {
            System.out.println(videogameValorant);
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


# Get Videogames Videogame Id or Slug Leagues

```java
CompletableFuture<List<League>> getVideogamesVideogameIdOrSlugLeaguesAsync(
    final VideogameIDOrSlug videogameIdOrSlug,
    final SearchOverLeagues search,
    final List<SortOverLeagueEnum> sort,
    final RangeOverLeagues range,
    final FilterOverLeagues filter,
    final GetVideogamesVideogameIdOrSlugLeaguesPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `videogameIdOrSlug` | [`VideogameIDOrSlug`](../../doc/models/containers/videogame-id-or-slug.md) | Template, Required | A videogame ID or slug |
| `search` | [`SearchOverLeagues`](../../doc/models/search-over-leagues.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverLeagueEnum>`](../../doc/models/sort-over-league-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverLeagues`](../../doc/models/range-over-leagues.md) | Query, Optional | Options to select results within ranges |
| `filter` | [`FilterOverLeagues`](../../doc/models/filter-over-leagues.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `page` | [`GetVideogamesVideogameIdOrSlugLeaguesPage`](../../doc/models/containers/get-videogames-videogame-id-or-slug-leagues-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<League>`](../../doc/models/league.md)

## Example Usage

```java
VideogameIDOrSlug videogameIdOrSlug = VideogameIDOrSlug.fromVideogameID(
    VideogameIDEnum.ENUM_4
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

GetVideogamesVideogameIdOrSlugLeaguesPage page = GetVideogamesVideogameIdOrSlugLeaguesPage.fromNumber(
    1
);
Integer perPage = 5;

videogamesController.getVideogamesVideogameIdOrSlugLeaguesAsync(videogameIdOrSlug, search, sort, range, null, page, perPage).thenAccept(result -> {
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


# Get Videogames Videogame Id or Slug Series

List series for the given videogame

```java
CompletableFuture<List<Serie>> getVideogamesVideogameIdOrSlugSeriesAsync(
    final VideogameIDOrSlug videogameIdOrSlug,
    final FilterOverSeries filter,
    final SearchOverSeries search,
    final List<SortOverSeriesEnum> sort,
    final RangeOverSeries range,
    final GetVideogamesVideogameIdOrSlugSeriesPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `videogameIdOrSlug` | [`VideogameIDOrSlug`](../../doc/models/containers/videogame-id-or-slug.md) | Template, Required | A videogame ID or slug |
| `filter` | [`FilterOverSeries`](../../doc/models/filter-over-series.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverSeries`](../../doc/models/search-over-series.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverSeriesEnum>`](../../doc/models/sort-over-series-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverSeries`](../../doc/models/range-over-series.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetVideogamesVideogameIdOrSlugSeriesPage`](../../doc/models/containers/get-videogames-videogame-id-or-slug-series-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Serie>`](../../doc/models/serie.md)

## Example Usage

```java
VideogameIDOrSlug videogameIdOrSlug = VideogameIDOrSlug.fromVideogameID(
    VideogameIDEnum.ENUM_4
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

GetVideogamesVideogameIdOrSlugSeriesPage page = GetVideogamesVideogameIdOrSlugSeriesPage.fromNumber(
    1
);
Integer perPage = 5;

videogamesController.getVideogamesVideogameIdOrSlugSeriesAsync(videogameIdOrSlug, null, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Videogames Videogame Id or Slug Tournaments

List tournaments of the given videogame

```java
CompletableFuture<List<ShortTournament>> getVideogamesVideogameIdOrSlugTournamentsAsync(
    final VideogameIDOrSlug videogameIdOrSlug,
    final FilterOverShortTournaments filter,
    final RangeOverShortTournaments range,
    final List<SortOverShortTournamentEnum> sort,
    final SearchOverShortTournaments search,
    final GetVideogamesVideogameIdOrSlugTournamentsPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `videogameIdOrSlug` | [`VideogameIDOrSlug`](../../doc/models/containers/videogame-id-or-slug.md) | Template, Required | A videogame ID or slug |
| `filter` | [`FilterOverShortTournaments`](../../doc/models/filter-over-short-tournaments.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `range` | [`RangeOverShortTournaments`](../../doc/models/range-over-short-tournaments.md) | Query, Optional | Options to select results within ranges |
| `sort` | [`List<SortOverShortTournamentEnum>`](../../doc/models/sort-over-short-tournament-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `search` | [`SearchOverShortTournaments`](../../doc/models/search-over-short-tournaments.md) | Query, Optional | Options to search results |
| `page` | [`GetVideogamesVideogameIdOrSlugTournamentsPage`](../../doc/models/containers/get-videogames-videogame-id-or-slug-tournaments-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<ShortTournament>`](../../doc/models/short-tournament.md)

## Example Usage

```java
VideogameIDOrSlug videogameIdOrSlug = VideogameIDOrSlug.fromVideogameID(
    VideogameIDEnum.ENUM_4
);
GetVideogamesVideogameIdOrSlugTournamentsPage page = GetVideogamesVideogameIdOrSlugTournamentsPage.fromNumber(
    1
);
Integer perPage = 5;

videogamesController.getVideogamesVideogameIdOrSlugTournamentsAsync(videogameIdOrSlug, null, null, null, null, page, perPage).thenAccept(result -> {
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


# Get Videogames Videogame Id or Slug Versions

List available versions for a given videogame

```java
CompletableFuture<List<ShortVideogameVersion>> getVideogamesVideogameIdOrSlugVersionsAsync(
    final VideogameIDOrSlug videogameIdOrSlug,
    final FilterOverShortVideogameVersions filter,
    final RangeOverShortVideogameVersions range,
    final List<SortOverShortVideogameVersionEnum> sort,
    final SearchOverShortVideogameVersions search,
    final GetVideogamesVideogameIdOrSlugVersionsPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `videogameIdOrSlug` | [`VideogameIDOrSlug`](../../doc/models/containers/videogame-id-or-slug.md) | Template, Required | A videogame ID or slug |
| `filter` | [`FilterOverShortVideogameVersions`](../../doc/models/filter-over-short-videogame-versions.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `range` | [`RangeOverShortVideogameVersions`](../../doc/models/range-over-short-videogame-versions.md) | Query, Optional | Options to select results within ranges |
| `sort` | [`List<SortOverShortVideogameVersionEnum>`](../../doc/models/sort-over-short-videogame-version-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `search` | [`SearchOverShortVideogameVersions`](../../doc/models/search-over-short-videogame-versions.md) | Query, Optional | Options to search results |
| `page` | [`GetVideogamesVideogameIdOrSlugVersionsPage`](../../doc/models/containers/get-videogames-videogame-id-or-slug-versions-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<ShortVideogameVersion>`](../../doc/models/short-videogame-version.md)

## Example Usage

```java
VideogameIDOrSlug videogameIdOrSlug = VideogameIDOrSlug.fromVideogameID(
    VideogameIDEnum.ENUM_4
);
GetVideogamesVideogameIdOrSlugVersionsPage page = GetVideogamesVideogameIdOrSlugVersionsPage.fromNumber(
    1
);
Integer perPage = 5;

videogamesController.getVideogamesVideogameIdOrSlugVersionsAsync(videogameIdOrSlug, null, null, null, null, page, perPage).thenAccept(result -> {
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
    "current": false,
    "name": "10.10.3216176"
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

