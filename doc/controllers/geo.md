# Geo

Geo Endpoints

```java
GeoController geoController = client.getGeoController();
```

## Class Name

`GeoController`

## Methods

* [Find Admin Divisions Using GET](../../doc/controllers/geo.md#find-admin-divisions-using-get)
* [Get Admin Division Using GET](../../doc/controllers/geo.md#get-admin-division-using-get)
* [Find Cities Near Admin Division Using GET](../../doc/controllers/geo.md#find-cities-near-admin-division-using-get)
* [Find Divisions Near Admin Division Using GET](../../doc/controllers/geo.md#find-divisions-near-admin-division-using-get)
* [Find Cities Using GET](../../doc/controllers/geo.md#find-cities-using-get)
* [Get City Using GET](../../doc/controllers/geo.md#get-city-using-get)
* [Get City Date Time Using GET](../../doc/controllers/geo.md#get-city-date-time-using-get)
* [Get City Distance Using GET](../../doc/controllers/geo.md#get-city-distance-using-get)
* [Get City Located in Using GET](../../doc/controllers/geo.md#get-city-located-in-using-get)
* [Find Cities Near City Using GET](../../doc/controllers/geo.md#find-cities-near-city-using-get)
* [Get City Time Using GET](../../doc/controllers/geo.md#get-city-time-using-get)
* [Get Countries Using GET](../../doc/controllers/geo.md#get-countries-using-get)
* [Get Country Using GET](../../doc/controllers/geo.md#get-country-using-get)
* [Get Regions Using GET](../../doc/controllers/geo.md#get-regions-using-get)
* [Get Region Using GET](../../doc/controllers/geo.md#get-region-using-get)
* [Find Region Divisions Using GET](../../doc/controllers/geo.md#find-region-divisions-using-get)
* [Find Region Cities Using GET](../../doc/controllers/geo.md#find-region-cities-using-get)
* [Find Cities Near Location Using GET](../../doc/controllers/geo.md#find-cities-near-location-using-get)
* [Find Divisions Near Location Using GET](../../doc/controllers/geo.md#find-divisions-near-location-using-get)


# Find Admin Divisions Using GET

Find administrative divisions, filtering by optional criteria. If no criteria are set, you will get back all
known divisions.

```java
CompletableFuture<PopulatedPlacesResponse> findAdminDivisionsUsingGETAsync(
    final String location,
    final Integer radius,
    final String distanceUnit,
    final String countryIds,
    final String excludedCountryIds,
    final Integer minPopulation,
    final Integer maxPopulation,
    final String namePrefix,
    final Boolean namePrefixDefaultLangResults,
    final String timeZoneIds,
    final Boolean asciiMode,
    final Boolean hateoasMode,
    final String languageCode,
    final Integer limit,
    final Integer offset,
    final String sort,
    final String includeDeleted)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location` | `String` | Query, Optional | Only places near this location. Latitude/longitude in ISO-6709 format: ±DD.DDDD±DDD.DDDD |
| `radius` | `Integer` | Query, Optional | The location radius within which to find places |
| `distanceUnit` | `String` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `"MI"` |
| `countryIds` | `String` | Query, Optional | Only places in these countries (comma-delimited country codes or WikiData ids) |
| `excludedCountryIds` | `String` | Query, Optional | Only places NOT in these countries (comma-delimited country codes or WikiData ids) |
| `minPopulation` | `Integer` | Query, Optional | Only places having at least this population |
| `maxPopulation` | `Integer` | Query, Optional | Only places having no more than this population |
| `namePrefix` | `String` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `Boolean` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `timeZoneIds` | `String` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `asciiMode` | `Boolean` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `Boolean` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `String` | Query, Optional | Display results in this language |
| `limit` | `Integer` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `Integer` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `String` | Query, Optional | How to sort places.<br>Format: ±SORT_FIELD,±SORT_FIELD<br>where SORT_FIELD = countryCode \| elevation \| name \| population |
| `includeDeleted` | `String` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `"NONE"` |

## Response Type

[`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md)

## Example Usage

```java
String distanceUnit = "MI";
Boolean namePrefixDefaultLangResults = true;
Boolean asciiMode = false;
Boolean hateoasMode = true;
Integer limit = 10;
Integer offset = 0;
String includeDeleted = "NONE";

geoController.findAdminDivisionsUsingGETAsync(null, null, distanceUnit, null, null, null, null, null, namePrefixDefaultLangResults, null, asciiMode, hateoasMode, null, limit, offset, null, includeDeleted).thenAccept(result -> {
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
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `ApiException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get Admin Division Using GET

Get the details for a specific administrative division, including location coordinates, population, and
elevation above sea-level (if available).

```java
CompletableFuture<PopulatedPlaceResponse> getAdminDivisionUsingGETAsync(
    final String divisionId,
    final Boolean asciiMode,
    final String languageCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `divisionId` | `String` | Template, Required | An admin-division id (either native 'id' or 'wikiDataId') |
| `asciiMode` | `Boolean` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `languageCode` | `String` | Query, Optional | Display results in this language |

## Response Type

[`PopulatedPlaceResponse`](../../doc/models/populated-place-response.md)

## Example Usage

```java
String divisionId = "divisionId2";
Boolean asciiMode = false;

geoController.getAdminDivisionUsingGETAsync(divisionId, asciiMode, null).thenAccept(result -> {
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
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `ApiException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Find Cities Near Admin Division Using GET

Find cities near the given administrative division, filtering by optional criteria. If no criteria are set, you
will get back all known cities.

```java
CompletableFuture<PopulatedPlacesResponse> findCitiesNearAdminDivisionUsingGETAsync(
    final String divisionId,
    final Integer radius,
    final String distanceUnit,
    final String countryIds,
    final String excludedCountryIds,
    final Integer minPopulation,
    final Integer maxPopulation,
    final String namePrefix,
    final Boolean namePrefixDefaultLangResults,
    final String timeZoneIds,
    final String types,
    final Boolean asciiMode,
    final Boolean hateoasMode,
    final String languageCode,
    final Integer limit,
    final Integer offset,
    final String sort,
    final String includeDeleted)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `divisionId` | `String` | Template, Required | An admin-division id (either native 'id' or 'wikiDataId') |
| `radius` | `Integer` | Query, Optional | The location radius within which to find places |
| `distanceUnit` | `String` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `"MI"` |
| `countryIds` | `String` | Query, Optional | Only places in these countries (comma-delimited country codes or WikiData ids) |
| `excludedCountryIds` | `String` | Query, Optional | Only places NOT in these countries (comma-delimited country codes or WikiData ids) |
| `minPopulation` | `Integer` | Query, Optional | Only places having at least this population |
| `maxPopulation` | `Integer` | Query, Optional | Only places having no more than this population |
| `namePrefix` | `String` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `Boolean` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `timeZoneIds` | `String` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `types` | `String` | Query, Optional | Only places for these types (comma-delimited): CITY \| ADM2 |
| `asciiMode` | `Boolean` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `Boolean` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `String` | Query, Optional | Display results in this language |
| `limit` | `Integer` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `Integer` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `String` | Query, Optional | How to sort places.<br>Format: ±SORT_FIELD,±SORT_FIELD<br>where SORT_FIELD = countryCode \| elevation \| name \| population |
| `includeDeleted` | `String` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `"NONE"` |

## Response Type

[`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md)

## Example Usage

```java
String divisionId = "divisionId2";
String distanceUnit = "MI";
Boolean namePrefixDefaultLangResults = true;
Boolean asciiMode = false;
Boolean hateoasMode = true;
Integer limit = 10;
Integer offset = 0;
String includeDeleted = "NONE";

geoController.findCitiesNearAdminDivisionUsingGETAsync(divisionId, null, distanceUnit, null, null, null, null, null, namePrefixDefaultLangResults, null, null, asciiMode, hateoasMode, null, limit, offset, null, includeDeleted).thenAccept(result -> {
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
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `ApiException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Find Divisions Near Admin Division Using GET

Find administrative divisions near the given origin division, filtering by optional criteria. If no criteria
are set, you will get back all known divisions.

```java
CompletableFuture<PopulatedPlacesResponse> findDivisionsNearAdminDivisionUsingGETAsync(
    final String divisionId,
    final Integer radius,
    final String distanceUnit,
    final String countryIds,
    final String excludedCountryIds,
    final Integer minPopulation,
    final Integer maxPopulation,
    final String namePrefix,
    final Boolean namePrefixDefaultLangResults,
    final String timeZoneIds,
    final Boolean asciiMode,
    final Boolean hateoasMode,
    final String languageCode,
    final Integer limit,
    final Integer offset,
    final String sort,
    final String includeDeleted)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `divisionId` | `String` | Template, Required | An admin-division id (either native 'id' or 'wikiDataId') |
| `radius` | `Integer` | Query, Optional | The location radius within which to find places |
| `distanceUnit` | `String` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `"MI"` |
| `countryIds` | `String` | Query, Optional | Only places in these countries (comma-delimited country codes or WikiData ids) |
| `excludedCountryIds` | `String` | Query, Optional | Only places NOT in these countries (comma-delimited country codes or WikiData ids) |
| `minPopulation` | `Integer` | Query, Optional | Only places having at least this population |
| `maxPopulation` | `Integer` | Query, Optional | Only places having no more than this population |
| `namePrefix` | `String` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `Boolean` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `timeZoneIds` | `String` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `asciiMode` | `Boolean` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `Boolean` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `String` | Query, Optional | Display results in this language |
| `limit` | `Integer` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `Integer` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `String` | Query, Optional | How to sort places.<br>Format: ±SORT_FIELD,±SORT_FIELD<br>where SORT_FIELD = countryCode \| elevation \| name \| population |
| `includeDeleted` | `String` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `"NONE"` |

## Response Type

[`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md)

## Example Usage

```java
String divisionId = "divisionId2";
String distanceUnit = "MI";
Boolean namePrefixDefaultLangResults = true;
Boolean asciiMode = false;
Boolean hateoasMode = true;
Integer limit = 10;
Integer offset = 0;
String includeDeleted = "NONE";

geoController.findDivisionsNearAdminDivisionUsingGETAsync(divisionId, null, distanceUnit, null, null, null, null, null, namePrefixDefaultLangResults, null, asciiMode, hateoasMode, null, limit, offset, null, includeDeleted).thenAccept(result -> {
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
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `ApiException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Find Cities Using GET

Find cities, filtering by optional criteria. If no criteria are set, you will get back all known cities.

```java
CompletableFuture<PopulatedPlacesResponse> findCitiesUsingGETAsync(
    final String location,
    final Integer radius,
    final String distanceUnit,
    final String countryIds,
    final String excludedCountryIds,
    final Integer minPopulation,
    final Integer maxPopulation,
    final String namePrefix,
    final Boolean namePrefixDefaultLangResults,
    final String timeZoneIds,
    final String types,
    final Boolean asciiMode,
    final Boolean hateoasMode,
    final String languageCode,
    final Integer limit,
    final Integer offset,
    final String sort,
    final String includeDeleted)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location` | `String` | Query, Optional | Only places near this location. Latitude/longitude in ISO-6709 format: ±DD.DDDD±DDD.DDDD |
| `radius` | `Integer` | Query, Optional | The location radius within which to find places |
| `distanceUnit` | `String` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `"MI"` |
| `countryIds` | `String` | Query, Optional | Only places in these countries (comma-delimited country codes or WikiData ids) |
| `excludedCountryIds` | `String` | Query, Optional | Only places NOT in these countries (comma-delimited country codes or WikiData ids) |
| `minPopulation` | `Integer` | Query, Optional | Only places having at least this population |
| `maxPopulation` | `Integer` | Query, Optional | Only places having no more than this population |
| `namePrefix` | `String` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `Boolean` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `timeZoneIds` | `String` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `types` | `String` | Query, Optional | Only places for these types (comma-delimited): CITY \| ADM2 |
| `asciiMode` | `Boolean` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `Boolean` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `String` | Query, Optional | Display results in this language |
| `limit` | `Integer` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `Integer` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `String` | Query, Optional | How to sort places.<br>Format: ±SORT_FIELD,±SORT_FIELD<br>where SORT_FIELD = countryCode \| elevation \| name \| population |
| `includeDeleted` | `String` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `"NONE"` |

## Response Type

[`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md)

## Example Usage

```java
String distanceUnit = "MI";
Boolean namePrefixDefaultLangResults = true;
Boolean asciiMode = false;
Boolean hateoasMode = true;
Integer limit = 10;
Integer offset = 0;
String includeDeleted = "NONE";

geoController.findCitiesUsingGETAsync(null, null, distanceUnit, null, null, null, null, null, namePrefixDefaultLangResults, null, null, asciiMode, hateoasMode, null, limit, offset, null, includeDeleted).thenAccept(result -> {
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
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `ApiException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get City Using GET

Get the details for a specific city, including location coordinates, population, and elevation above sea-level
(if available).

```java
CompletableFuture<PopulatedPlaceResponse> getCityUsingGETAsync(
    final String cityId,
    final Boolean asciiMode,
    final String languageCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cityId` | `String` | Template, Required | A city id (either native 'id' or 'wikiDataId') |
| `asciiMode` | `Boolean` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `languageCode` | `String` | Query, Optional | Display results in this language |

## Response Type

[`PopulatedPlaceResponse`](../../doc/models/populated-place-response.md)

## Example Usage

```java
String cityId = "cityId4";
Boolean asciiMode = false;

geoController.getCityUsingGETAsync(cityId, asciiMode, null).thenAccept(result -> {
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
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `ApiException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get City Date Time Using GET

Get city date-time

```java
CompletableFuture<DateTimeResponse> getCityDateTimeUsingGETAsync(
    final String cityId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cityId` | `String` | Template, Required | A city id (either native 'id' or 'wikiDataId') |

## Response Type

[`DateTimeResponse`](../../doc/models/date-time-response.md)

## Example Usage

```java
String cityId = "cityId4";

geoController.getCityDateTimeUsingGETAsync(cityId).thenAccept(result -> {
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
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `ApiException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get City Distance Using GET

Get distance from the given city

```java
CompletableFuture<DistanceResponse> getCityDistanceUsingGETAsync(
    final String cityId,
    final String toCityId,
    final String distanceUnit)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cityId` | `String` | Template, Required | A city id (either native 'id' or 'wikiDataId') |
| `toCityId` | `String` | Query, Required | Distance to this city |
| `distanceUnit` | `String` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `"MI"` |

## Response Type

[`DistanceResponse`](../../doc/models/distance-response.md)

## Example Usage

```java
String cityId = "cityId4";
String toCityId = "toCityId8";
String distanceUnit = "MI";

geoController.getCityDistanceUsingGETAsync(cityId, toCityId, distanceUnit).thenAccept(result -> {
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
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `ApiException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get City Located in Using GET

Get the details for the containing populated place (e.g., its county or other administrative division), including location coordinates, population, and elevation above sea-level
(if available).

```java
CompletableFuture<PopulatedPlaceResponse> getCityLocatedInUsingGETAsync(
    final String cityId,
    final Boolean asciiMode,
    final String languageCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cityId` | `String` | Template, Required | A city id (either native 'id' or 'wikiDataId') |
| `asciiMode` | `Boolean` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `languageCode` | `String` | Query, Optional | Display results in this language |

## Response Type

[`PopulatedPlaceResponse`](../../doc/models/populated-place-response.md)

## Example Usage

```java
String cityId = "cityId4";
Boolean asciiMode = false;

geoController.getCityLocatedInUsingGETAsync(cityId, asciiMode, null).thenAccept(result -> {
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
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `ApiException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Find Cities Near City Using GET

Find cities near the given origin city, filtering by optional criteria. If no criteria are set, you will get
back all known cities.

```java
CompletableFuture<PopulatedPlacesResponse> findCitiesNearCityUsingGETAsync(
    final String cityId,
    final Integer radius,
    final String distanceUnit,
    final String countryIds,
    final String excludedCountryIds,
    final Integer minPopulation,
    final Integer maxPopulation,
    final String namePrefix,
    final Boolean namePrefixDefaultLangResults,
    final String timeZoneIds,
    final String types,
    final Boolean asciiMode,
    final Boolean hateoasMode,
    final String languageCode,
    final Integer limit,
    final Integer offset,
    final String sort,
    final String includeDeleted)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cityId` | `String` | Template, Required | A city id (either native 'id' or 'wikiDataId') |
| `radius` | `Integer` | Query, Optional | The location radius within which to find places |
| `distanceUnit` | `String` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `"MI"` |
| `countryIds` | `String` | Query, Optional | Only places in these countries (comma-delimited country codes or WikiData ids) |
| `excludedCountryIds` | `String` | Query, Optional | Only places NOT in these countries (comma-delimited country codes or WikiData ids) |
| `minPopulation` | `Integer` | Query, Optional | Only places having at least this population |
| `maxPopulation` | `Integer` | Query, Optional | Only places having no more than this population |
| `namePrefix` | `String` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `Boolean` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `timeZoneIds` | `String` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `types` | `String` | Query, Optional | Only places for these types (comma-delimited): CITY \| ADM2 |
| `asciiMode` | `Boolean` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `Boolean` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `String` | Query, Optional | Display results in this language |
| `limit` | `Integer` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `Integer` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `String` | Query, Optional | How to sort places.<br>Format: ±SORT_FIELD,±SORT_FIELD<br>where SORT_FIELD = countryCode \| elevation \| name \| population |
| `includeDeleted` | `String` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `"NONE"` |

## Response Type

[`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md)

## Example Usage

```java
String cityId = "cityId4";
String distanceUnit = "MI";
Boolean namePrefixDefaultLangResults = true;
Boolean asciiMode = false;
Boolean hateoasMode = true;
Integer limit = 10;
Integer offset = 0;
String includeDeleted = "NONE";

geoController.findCitiesNearCityUsingGETAsync(cityId, null, distanceUnit, null, null, null, null, null, namePrefixDefaultLangResults, null, null, asciiMode, hateoasMode, null, limit, offset, null, includeDeleted).thenAccept(result -> {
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
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `ApiException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get City Time Using GET

Get city time

```java
CompletableFuture<TimeResponse> getCityTimeUsingGETAsync(
    final String cityId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cityId` | `String` | Template, Required | A city id (either native 'id' or 'wikiDataId') |

## Response Type

[`TimeResponse`](../../doc/models/time-response.md)

## Example Usage

```java
String cityId = "cityId4";

geoController.getCityTimeUsingGETAsync(cityId).thenAccept(result -> {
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
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `ApiException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get Countries Using GET

Find countries, filtering by optional criteria. If no criteria are set, you will get back all known countries.

```java
CompletableFuture<CountriesResponse> getCountriesUsingGETAsync(
    final String currencyCode,
    final String namePrefix,
    final Boolean namePrefixDefaultLangResults,
    final Boolean asciiMode,
    final Boolean hateoasMode,
    final String languageCode,
    final Integer limit,
    final Integer offset,
    final String sort)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `currencyCode` | `String` | Query, Optional | Only countries supporting this currency |
| `namePrefix` | `String` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `Boolean` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `asciiMode` | `Boolean` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `Boolean` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `String` | Query, Optional | Display results in this language |
| `limit` | `Integer` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `Integer` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `String` | Query, Optional | How to sort countries.<br>Format: ±SORT_FIELD<br>where SORT_FIELD = code \| name |

## Response Type

[`CountriesResponse`](../../doc/models/countries-response.md)

## Example Usage

```java
Boolean namePrefixDefaultLangResults = true;
Boolean asciiMode = false;
Boolean hateoasMode = true;
Integer limit = 10;
Integer offset = 0;

geoController.getCountriesUsingGETAsync(null, null, namePrefixDefaultLangResults, asciiMode, hateoasMode, null, limit, offset, null).thenAccept(result -> {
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
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `ApiException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get Country Using GET

Get the details for a specific country, including number of regions.

```java
CompletableFuture<CountryResponse> getCountryUsingGETAsync(
    final String countryId,
    final Boolean asciiMode,
    final String languageCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `countryId` | `String` | Template, Required | An ISO-3166 country code or WikiData id |
| `asciiMode` | `Boolean` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `languageCode` | `String` | Query, Optional | Display results in this language |

## Response Type

[`CountryResponse`](../../doc/models/country-response.md)

## Example Usage

```java
String countryId = "countryId6";
Boolean asciiMode = false;

geoController.getCountryUsingGETAsync(countryId, asciiMode, null).thenAccept(result -> {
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
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `ApiException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get Regions Using GET

Get all regions in a specific country. These could be states, provinces, districts, or otherwise major
political divisions.

```java
CompletableFuture<CountryRegionsResponse> getRegionsUsingGETAsync(
    final String countryId,
    final String namePrefix,
    final Boolean namePrefixDefaultLangResults,
    final Boolean asciiMode,
    final Boolean hateoasMode,
    final String languageCode,
    final Integer limit,
    final Integer offset,
    final String sort)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `countryId` | `String` | Template, Required | An ISO-3166 country code or WikiData id |
| `namePrefix` | `String` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `Boolean` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `asciiMode` | `Boolean` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `Boolean` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `String` | Query, Optional | Display results in this language |
| `limit` | `Integer` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `Integer` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `String` | Query, Optional | How to sort regions.<br>Format: ±SORT_FIELD<br>where SORT_FIELD = fipsCode \| isoCode \| name |

## Response Type

[`CountryRegionsResponse`](../../doc/models/country-regions-response.md)

## Example Usage

```java
String countryId = "countryId6";
Boolean namePrefixDefaultLangResults = true;
Boolean asciiMode = false;
Boolean hateoasMode = true;
Integer limit = 10;
Integer offset = 0;

geoController.getRegionsUsingGETAsync(countryId, null, namePrefixDefaultLangResults, asciiMode, hateoasMode, null, limit, offset, null).thenAccept(result -> {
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
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `ApiException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Get Region Using GET

Get the details of a specific country region, including number of cities.

```java
CompletableFuture<CountryRegionResponse> getRegionUsingGETAsync(
    final String countryId,
    final String regionCode,
    final Boolean asciiMode,
    final String languageCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `countryId` | `String` | Template, Required | An ISO-3166 country code or WikiData id |
| `regionCode` | `String` | Template, Required | An ISO-3166 or FIPS region code |
| `asciiMode` | `Boolean` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `languageCode` | `String` | Query, Optional | Display results in this language |

## Response Type

[`CountryRegionResponse`](../../doc/models/country-region-response.md)

## Example Usage

```java
String countryId = "countryId6";
String regionCode = "regionCode4";
Boolean asciiMode = false;

geoController.getRegionUsingGETAsync(countryId, regionCode, asciiMode, null).thenAccept(result -> {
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
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `ApiException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Find Region Divisions Using GET

Get the administrative divisions in a specific country region. The country and region info is omitted in the
response.

```java
CompletableFuture<PopulatedPlacesResponse> findRegionDivisionsUsingGETAsync(
    final String countryId,
    final String regionCode,
    final Integer minPopulation,
    final Integer maxPopulation,
    final String namePrefix,
    final Boolean namePrefixDefaultLangResults,
    final String timeZoneIds,
    final Boolean asciiMode,
    final Boolean hateoasMode,
    final String languageCode,
    final Integer limit,
    final Integer offset,
    final String sort,
    final String includeDeleted)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `countryId` | `String` | Template, Required | An ISO-3166 country code or WikiData id |
| `regionCode` | `String` | Template, Required | An ISO-3166 or FIPS region code |
| `minPopulation` | `Integer` | Query, Optional | Only places having at least this population |
| `maxPopulation` | `Integer` | Query, Optional | Only places having no more than this population |
| `namePrefix` | `String` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `Boolean` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `timeZoneIds` | `String` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `asciiMode` | `Boolean` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `Boolean` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `String` | Query, Optional | Display results in this language |
| `limit` | `Integer` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `Integer` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `String` | Query, Optional | How to sort place results.<br>'Format: ±SORT_FIELD,±SORT_FIELD'<br>where SORT_FIELD = elevation \| name \| population |
| `includeDeleted` | `String` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `"NONE"` |

## Response Type

[`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md)

## Example Usage

```java
String countryId = "countryId6";
String regionCode = "regionCode4";
Boolean namePrefixDefaultLangResults = true;
Boolean asciiMode = false;
Boolean hateoasMode = true;
Integer limit = 10;
Integer offset = 0;
String includeDeleted = "NONE";

geoController.findRegionDivisionsUsingGETAsync(countryId, regionCode, null, null, null, namePrefixDefaultLangResults, null, asciiMode, hateoasMode, null, limit, offset, null, includeDeleted).thenAccept(result -> {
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
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `ApiException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Find Region Cities Using GET

Get the cities in a specific country region. The country and region info is omitted in the response.

```java
CompletableFuture<PopulatedPlacesResponse> findRegionCitiesUsingGETAsync(
    final String countryId,
    final String regionCode,
    final Integer minPopulation,
    final Integer maxPopulation,
    final String namePrefix,
    final Boolean namePrefixDefaultLangResults,
    final String timeZoneIds,
    final String types,
    final Boolean asciiMode,
    final Boolean hateoasMode,
    final String languageCode,
    final Integer limit,
    final Integer offset,
    final String sort,
    final String includeDeleted)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `countryId` | `String` | Template, Required | An ISO-3166 country code or WikiData id |
| `regionCode` | `String` | Template, Required | An ISO-3166 or FIPS region code |
| `minPopulation` | `Integer` | Query, Optional | Only places having at least this population |
| `maxPopulation` | `Integer` | Query, Optional | Only places having no more than this population |
| `namePrefix` | `String` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `Boolean` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `timeZoneIds` | `String` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `types` | `String` | Query, Optional | Only places for these types (comma-delimited): CITY \| ADM2 |
| `asciiMode` | `Boolean` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `Boolean` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `String` | Query, Optional | Display results in this language |
| `limit` | `Integer` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `Integer` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `String` | Query, Optional | How to sort place results.<br>'Format: ±SORT_FIELD,±SORT_FIELD'<br>where SORT_FIELD = elevation \| name \| population |
| `includeDeleted` | `String` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `"NONE"` |

## Response Type

[`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md)

## Example Usage

```java
String countryId = "countryId6";
String regionCode = "regionCode4";
Boolean namePrefixDefaultLangResults = true;
Boolean asciiMode = false;
Boolean hateoasMode = true;
Integer limit = 10;
Integer offset = 0;
String includeDeleted = "NONE";

geoController.findRegionCitiesUsingGETAsync(countryId, regionCode, null, null, null, namePrefixDefaultLangResults, null, null, asciiMode, hateoasMode, null, limit, offset, null, includeDeleted).thenAccept(result -> {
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
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `ApiException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 404 | 404 - Not Found | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Find Cities Near Location Using GET

Find cities near the given location, filtering by optional criteria. If no criteria are set, you will get back
all known cities.

```java
CompletableFuture<PopulatedPlacesResponse> findCitiesNearLocationUsingGETAsync(
    final String locationId,
    final Integer radius,
    final String distanceUnit,
    final String countryIds,
    final String excludedCountryIds,
    final Integer minPopulation,
    final Integer maxPopulation,
    final String namePrefix,
    final Boolean namePrefixDefaultLangResults,
    final String timeZoneIds,
    final String types,
    final Boolean asciiMode,
    final Boolean hateoasMode,
    final String languageCode,
    final Integer limit,
    final Integer offset,
    final String sort,
    final String includeDeleted)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `locationId` | `String` | Template, Required | A latitude/longitude in ISO-6709 format: ±DD.DDDD±DDD.DDDD |
| `radius` | `Integer` | Query, Optional | The location radius within which to find places |
| `distanceUnit` | `String` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `"MI"` |
| `countryIds` | `String` | Query, Optional | Only places in these countries (comma-delimited country codes or WikiData ids) |
| `excludedCountryIds` | `String` | Query, Optional | Only places NOT in these countries (comma-delimited country codes or WikiData ids) |
| `minPopulation` | `Integer` | Query, Optional | Only places having at least this population |
| `maxPopulation` | `Integer` | Query, Optional | Only places having no more than this population |
| `namePrefix` | `String` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `Boolean` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `timeZoneIds` | `String` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `types` | `String` | Query, Optional | Only places for these types (comma-delimited): CITY \| ADM2 |
| `asciiMode` | `Boolean` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `Boolean` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `String` | Query, Optional | Display results in this language |
| `limit` | `Integer` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `Integer` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `String` | Query, Optional | How to sort places.<br>Format: ±SORT_FIELD,±SORT_FIELD<br>where SORT_FIELD = countryCode \| elevation \| name \| population |
| `includeDeleted` | `String` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `"NONE"` |

## Response Type

[`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md)

## Example Usage

```java
String locationId = "locationId2";
String distanceUnit = "MI";
Boolean namePrefixDefaultLangResults = true;
Boolean asciiMode = false;
Boolean hateoasMode = true;
Integer limit = 10;
Integer offset = 0;
String includeDeleted = "NONE";

geoController.findCitiesNearLocationUsingGETAsync(locationId, null, distanceUnit, null, null, null, null, null, namePrefixDefaultLangResults, null, null, asciiMode, hateoasMode, null, limit, offset, null, includeDeleted).thenAccept(result -> {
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
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `ApiException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |


# Find Divisions Near Location Using GET

Find administrative divisions near the given location, filtering by optional criteria. If no criteria are set,
you will get back all known divisions.

```java
CompletableFuture<PopulatedPlacesResponse> findDivisionsNearLocationUsingGETAsync(
    final String locationId,
    final Integer radius,
    final String distanceUnit,
    final String countryIds,
    final String excludedCountryIds,
    final Integer minPopulation,
    final Integer maxPopulation,
    final String namePrefix,
    final Boolean namePrefixDefaultLangResults,
    final String timeZoneIds,
    final Boolean asciiMode,
    final Boolean hateoasMode,
    final String languageCode,
    final Integer limit,
    final Integer offset,
    final String sort,
    final String includeDeleted)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `locationId` | `String` | Template, Required | A latitude/longitude in ISO-6709 format: ±DD.DDDD±DDD.DDDD |
| `radius` | `Integer` | Query, Optional | The location radius within which to find places |
| `distanceUnit` | `String` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `"MI"` |
| `countryIds` | `String` | Query, Optional | Only places in these countries (comma-delimited country codes or WikiData ids) |
| `excludedCountryIds` | `String` | Query, Optional | Only places NOT in these countries (comma-delimited country codes or WikiData ids) |
| `minPopulation` | `Integer` | Query, Optional | Only places having at least this population |
| `maxPopulation` | `Integer` | Query, Optional | Only places having no more than this population |
| `namePrefix` | `String` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `Boolean` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `timeZoneIds` | `String` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `asciiMode` | `Boolean` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `Boolean` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `String` | Query, Optional | Display results in this language |
| `limit` | `Integer` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `Integer` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `String` | Query, Optional | How to sort places.<br>Format: ±SORT_FIELD,±SORT_FIELD<br>where SORT_FIELD = countryCode \| elevation \| name \| population |
| `includeDeleted` | `String` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `"NONE"` |

## Response Type

[`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md)

## Example Usage

```java
String locationId = "locationId2";
String distanceUnit = "MI";
Boolean namePrefixDefaultLangResults = true;
Boolean asciiMode = false;
Boolean hateoasMode = true;
Integer limit = 10;
Integer offset = 0;
String includeDeleted = "NONE";

geoController.findDivisionsNearLocationUsingGETAsync(locationId, null, distanceUnit, null, null, null, null, null, namePrefixDefaultLangResults, null, asciiMode, hateoasMode, null, limit, offset, null, includeDeleted).thenAccept(result -> {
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
| 400 | 400 - Bad Request | [`BaseResponseException`](../../doc/models/base-response-exception.md) |
| 401 | 401 - Unauthorized | `ApiException` |
| 403 | 403 - Forbidden | [`BaseResponseException`](../../doc/models/base-response-exception.md) |

