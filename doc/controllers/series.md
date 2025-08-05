# Series

```java
SeriesController seriesController = client.getSeriesController();
```

## Class Name

`SeriesController`

## Methods

* [Get Series](../../doc/controllers/series.md#get-series)
* [Get Series Past](../../doc/controllers/series.md#get-series-past)
* [Get Series Running](../../doc/controllers/series.md#get-series-running)
* [Get Series Upcoming](../../doc/controllers/series.md#get-series-upcoming)
* [Get Series Serie Id or Slug](../../doc/controllers/series.md#get-series-serie-id-or-slug)
* [Get Series Serie Id or Slug Matches](../../doc/controllers/series.md#get-series-serie-id-or-slug-matches)
* [Get Series Serie Id or Slug Matches Past](../../doc/controllers/series.md#get-series-serie-id-or-slug-matches-past)
* [Get Series Serie Id or Slug Matches Running](../../doc/controllers/series.md#get-series-serie-id-or-slug-matches-running)
* [Get Series Serie Id or Slug Matches Upcoming](../../doc/controllers/series.md#get-series-serie-id-or-slug-matches-upcoming)
* [Get Series Serie Id or Slug Players](../../doc/controllers/series.md#get-series-serie-id-or-slug-players)
* [Get Series Serie Id or Slug Tournaments](../../doc/controllers/series.md#get-series-serie-id-or-slug-tournaments)


# Get Series

List series

```java
CompletableFuture<List<Serie>> getSeriesAsync(
    final FilterOverSeries filter,
    final SearchOverSeries search,
    final List<SortOverSeriesEnum> sort,
    final RangeOverSeries range,
    final GetSeriesPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `filter` | [`FilterOverSeries`](../../doc/models/filter-over-series.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverSeries`](../../doc/models/search-over-series.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverSeriesEnum>`](../../doc/models/sort-over-series-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverSeries`](../../doc/models/range-over-series.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetSeriesPage`](../../doc/models/containers/get-series-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Serie>`](../../doc/models/serie.md)

## Example Usage

```java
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

GetSeriesPage page = GetSeriesPage.fromNumber(
    1
);
Integer perPage = 5;

seriesController.getSeriesAsync(null, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Series Past

List past series

```java
CompletableFuture<List<Serie>> getSeriesPastAsync(
    final FilterOverSeries filter,
    final SearchOverSeries search,
    final List<SortOverSeriesEnum> sort,
    final RangeOverSeries range,
    final GetSeriesPastPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `filter` | [`FilterOverSeries`](../../doc/models/filter-over-series.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverSeries`](../../doc/models/search-over-series.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverSeriesEnum>`](../../doc/models/sort-over-series-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverSeries`](../../doc/models/range-over-series.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetSeriesPastPage`](../../doc/models/containers/get-series-past-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Serie>`](../../doc/models/serie.md)

## Example Usage

```java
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

GetSeriesPastPage page = GetSeriesPastPage.fromNumber(
    1
);
Integer perPage = 5;

seriesController.getSeriesPastAsync(null, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Series Running

List currently running series

```java
CompletableFuture<List<Serie>> getSeriesRunningAsync(
    final FilterOverSeries filter,
    final SearchOverSeries search,
    final List<SortOverSeriesEnum> sort,
    final RangeOverSeries range,
    final GetSeriesRunningPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `filter` | [`FilterOverSeries`](../../doc/models/filter-over-series.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverSeries`](../../doc/models/search-over-series.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverSeriesEnum>`](../../doc/models/sort-over-series-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverSeries`](../../doc/models/range-over-series.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetSeriesRunningPage`](../../doc/models/containers/get-series-running-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Serie>`](../../doc/models/serie.md)

## Example Usage

```java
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

GetSeriesRunningPage page = GetSeriesRunningPage.fromNumber(
    1
);
Integer perPage = 5;

seriesController.getSeriesRunningAsync(null, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Series Upcoming

List upcoming series

```java
CompletableFuture<List<Serie>> getSeriesUpcomingAsync(
    final FilterOverSeries filter,
    final SearchOverSeries search,
    final List<SortOverSeriesEnum> sort,
    final RangeOverSeries range,
    final GetSeriesUpcomingPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `filter` | [`FilterOverSeries`](../../doc/models/filter-over-series.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverSeries`](../../doc/models/search-over-series.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverSeriesEnum>`](../../doc/models/sort-over-series-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverSeries`](../../doc/models/range-over-series.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetSeriesUpcomingPage`](../../doc/models/containers/get-series-upcoming-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Serie>`](../../doc/models/serie.md)

## Example Usage

```java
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

GetSeriesUpcomingPage page = GetSeriesUpcomingPage.fromNumber(
    1
);
Integer perPage = 5;

seriesController.getSeriesUpcomingAsync(null, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Series Serie Id or Slug

Get a single serie by ID or by slug

```java
CompletableFuture<Serie> getSeriesSerieIdOrSlugAsync(
    final SerieIDOrSlug serieIdOrSlug)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `serieIdOrSlug` | [`SerieIDOrSlug`](../../doc/models/containers/serie-id-or-slug.md) | Template, Required | A serie ID or slug |

## Response Type

[`Serie`](../../doc/models/serie.md)

## Example Usage

```java
SerieIDOrSlug serieIdOrSlug = SerieIDOrSlug.fromNumber(
    22
);

seriesController.getSeriesSerieIdOrSlugAsync(serieIdOrSlug).thenAccept(result -> {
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


# Get Series Serie Id or Slug Matches

List matches of the given serie

```java
CompletableFuture<List<Match>> getSeriesSerieIdOrSlugMatchesAsync(
    final SerieIDOrSlug serieIdOrSlug,
    final FilterOverMatches filter,
    final SearchOverMatches search,
    final List<SortOverMatchEnum> sort,
    final RangeOverMatches range,
    final GetSeriesSerieIdOrSlugMatchesPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `serieIdOrSlug` | [`SerieIDOrSlug`](../../doc/models/containers/serie-id-or-slug.md) | Template, Required | A serie ID or slug |
| `filter` | [`FilterOverMatches`](../../doc/models/filter-over-matches.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverMatches`](../../doc/models/search-over-matches.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverMatchEnum>`](../../doc/models/sort-over-match-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverMatches`](../../doc/models/range-over-matches.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetSeriesSerieIdOrSlugMatchesPage`](../../doc/models/containers/get-series-serie-id-or-slug-matches-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Match>`](../../doc/models/match.md)

## Example Usage

```java
SerieIDOrSlug serieIdOrSlug = SerieIDOrSlug.fromNumber(
    22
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

GetSeriesSerieIdOrSlugMatchesPage page = GetSeriesSerieIdOrSlugMatchesPage.fromNumber(
    1
);
Integer perPage = 5;

seriesController.getSeriesSerieIdOrSlugMatchesAsync(serieIdOrSlug, filter, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Series Serie Id or Slug Matches Past

List past matches for the given serie

```java
CompletableFuture<List<Match>> getSeriesSerieIdOrSlugMatchesPastAsync(
    final SerieIDOrSlug serieIdOrSlug,
    final FilterOverMatches filter,
    final SearchOverMatches search,
    final List<SortOverMatchEnum> sort,
    final RangeOverMatches range,
    final GetSeriesSerieIdOrSlugMatchesPastPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `serieIdOrSlug` | [`SerieIDOrSlug`](../../doc/models/containers/serie-id-or-slug.md) | Template, Required | A serie ID or slug |
| `filter` | [`FilterOverMatches`](../../doc/models/filter-over-matches.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverMatches`](../../doc/models/search-over-matches.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverMatchEnum>`](../../doc/models/sort-over-match-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverMatches`](../../doc/models/range-over-matches.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetSeriesSerieIdOrSlugMatchesPastPage`](../../doc/models/containers/get-series-serie-id-or-slug-matches-past-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Match>`](../../doc/models/match.md)

## Example Usage

```java
SerieIDOrSlug serieIdOrSlug = SerieIDOrSlug.fromNumber(
    22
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

GetSeriesSerieIdOrSlugMatchesPastPage page = GetSeriesSerieIdOrSlugMatchesPastPage.fromNumber(
    1
);
Integer perPage = 5;

seriesController.getSeriesSerieIdOrSlugMatchesPastAsync(serieIdOrSlug, filter, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Series Serie Id or Slug Matches Running

List currently running matches for the given serie

```java
CompletableFuture<List<Match>> getSeriesSerieIdOrSlugMatchesRunningAsync(
    final SerieIDOrSlug serieIdOrSlug,
    final FilterOverMatches filter,
    final SearchOverMatches search,
    final List<SortOverMatchEnum> sort,
    final RangeOverMatches range,
    final GetSeriesSerieIdOrSlugMatchesRunningPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `serieIdOrSlug` | [`SerieIDOrSlug`](../../doc/models/containers/serie-id-or-slug.md) | Template, Required | A serie ID or slug |
| `filter` | [`FilterOverMatches`](../../doc/models/filter-over-matches.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverMatches`](../../doc/models/search-over-matches.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverMatchEnum>`](../../doc/models/sort-over-match-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverMatches`](../../doc/models/range-over-matches.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetSeriesSerieIdOrSlugMatchesRunningPage`](../../doc/models/containers/get-series-serie-id-or-slug-matches-running-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Match>`](../../doc/models/match.md)

## Example Usage

```java
SerieIDOrSlug serieIdOrSlug = SerieIDOrSlug.fromNumber(
    22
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

GetSeriesSerieIdOrSlugMatchesRunningPage page = GetSeriesSerieIdOrSlugMatchesRunningPage.fromNumber(
    1
);
Integer perPage = 5;

seriesController.getSeriesSerieIdOrSlugMatchesRunningAsync(serieIdOrSlug, filter, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Series Serie Id or Slug Matches Upcoming

List upcoming matches for the given serie

```java
CompletableFuture<List<Match>> getSeriesSerieIdOrSlugMatchesUpcomingAsync(
    final SerieIDOrSlug serieIdOrSlug,
    final FilterOverMatches filter,
    final SearchOverMatches search,
    final List<SortOverMatchEnum> sort,
    final RangeOverMatches range,
    final GetSeriesSerieIdOrSlugMatchesUpcomingPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `serieIdOrSlug` | [`SerieIDOrSlug`](../../doc/models/containers/serie-id-or-slug.md) | Template, Required | A serie ID or slug |
| `filter` | [`FilterOverMatches`](../../doc/models/filter-over-matches.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverMatches`](../../doc/models/search-over-matches.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverMatchEnum>`](../../doc/models/sort-over-match-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverMatches`](../../doc/models/range-over-matches.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetSeriesSerieIdOrSlugMatchesUpcomingPage`](../../doc/models/containers/get-series-serie-id-or-slug-matches-upcoming-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Match>`](../../doc/models/match.md)

## Example Usage

```java
SerieIDOrSlug serieIdOrSlug = SerieIDOrSlug.fromNumber(
    22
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

GetSeriesSerieIdOrSlugMatchesUpcomingPage page = GetSeriesSerieIdOrSlugMatchesUpcomingPage.fromNumber(
    1
);
Integer perPage = 5;

seriesController.getSeriesSerieIdOrSlugMatchesUpcomingAsync(serieIdOrSlug, filter, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Series Serie Id or Slug Players

List players for the given serie

```java
CompletableFuture<List<Player>> getSeriesSerieIdOrSlugPlayersAsync(
    final String serieIdOrSlug,
    final FilterOverPlayers filter,
    final SearchOverPlayers search,
    final List<SortOverPlayerEnum> sort,
    final RangeOverPlayers range,
    final GetSeriesSerieIdOrSlugPlayersPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `serieIdOrSlug` | `String` | Template, Required | Automatically added |
| `filter` | [`FilterOverPlayers`](../../doc/models/filter-over-players.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverPlayers`](../../doc/models/search-over-players.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverPlayerEnum>`](../../doc/models/sort-over-player-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverPlayers`](../../doc/models/range-over-players.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetSeriesSerieIdOrSlugPlayersPage`](../../doc/models/containers/get-series-serie-id-or-slug-players-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<Player>`](../../doc/models/player.md)

## Example Usage

```java
String serieIdOrSlug = "serie_id_or_slug4";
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

GetSeriesSerieIdOrSlugPlayersPage page = GetSeriesSerieIdOrSlugPlayersPage.fromNumber(
    1
);
Integer perPage = 5;

seriesController.getSeriesSerieIdOrSlugPlayersAsync(serieIdOrSlug, null, search, sort, range, page, perPage).thenAccept(result -> {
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


# Get Series Serie Id or Slug Tournaments

List tournaments of the given serie

```java
CompletableFuture<List<ShortTournament>> getSeriesSerieIdOrSlugTournamentsAsync(
    final SerieIDOrSlug serieIdOrSlug,
    final FilterOverShortTournaments filter,
    final SearchOverShortTournaments search,
    final List<SortOverShortTournamentEnum> sort,
    final RangeOverShortTournaments range,
    final GetSeriesSerieIdOrSlugTournamentsPage page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `serieIdOrSlug` | [`SerieIDOrSlug`](../../doc/models/containers/serie-id-or-slug.md) | Template, Required | A serie ID or slug |
| `filter` | [`FilterOverShortTournaments`](../../doc/models/filter-over-short-tournaments.md) | Query, Optional | Options to filter results. String fields are case sensitive |
| `search` | [`SearchOverShortTournaments`](../../doc/models/search-over-short-tournaments.md) | Query, Optional | Options to search results |
| `sort` | [`List<SortOverShortTournamentEnum>`](../../doc/models/sort-over-short-tournament-enum.md) | Query, Optional | Options to sort results<br><br>**Constraints**: *Minimum Items*: `1` |
| `range` | [`RangeOverShortTournaments`](../../doc/models/range-over-short-tournaments.md) | Query, Optional | Options to select results within ranges |
| `page` | [`GetSeriesSerieIdOrSlugTournamentsPage`](../../doc/models/containers/get-series-serie-id-or-slug-tournaments-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

[`List<ShortTournament>`](../../doc/models/short-tournament.md)

## Example Usage

```java
SerieIDOrSlug serieIdOrSlug = SerieIDOrSlug.fromNumber(
    22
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

GetSeriesSerieIdOrSlugTournamentsPage page = GetSeriesSerieIdOrSlugTournamentsPage.fromNumber(
    1
);
Integer perPage = 5;

seriesController.getSeriesSerieIdOrSlugTournamentsAsync(serieIdOrSlug, null, search, sort, range, page, perPage).thenAccept(result -> {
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

