# Locale

Locale Endpoints

```java
LocaleController localeController = client.getLocaleController();
```

## Class Name

`LocaleController`

## Methods

* [Get Currencies Using GET](../../doc/controllers/locale.md#get-currencies-using-get)
* [Get Languages Using GET](../../doc/controllers/locale.md#get-languages-using-get)
* [Get Locales Using GET](../../doc/controllers/locale.md#get-locales-using-get)
* [Get Timezones Using GET](../../doc/controllers/locale.md#get-timezones-using-get)
* [Get Time Zone Using GET](../../doc/controllers/locale.md#get-time-zone-using-get)
* [Get Time Zone Date Time Using GET](../../doc/controllers/locale.md#get-time-zone-date-time-using-get)
* [Get Time Zone Time Using GET](../../doc/controllers/locale.md#get-time-zone-time-using-get)


# Get Currencies Using GET

Find currencies, filtering by optional criteria. If no criteria are set, you will get back all known currencies.

```java
CompletableFuture<CurrenciesResponse> getCurrenciesUsingGETAsync(
    final String countryId,
    final Boolean hateoasMode,
    final Integer limit,
    final Integer offset)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `countryId` | `String` | Query, Required | Currencies for this country id |
| `hateoasMode` | `Boolean` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `limit` | `Integer` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `Integer` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |

## Response Type

[`CurrenciesResponse`](../../doc/models/currencies-response.md)

## Example Usage

```java
String countryId = "countryId6";
Boolean hateoasMode = true;
Integer limit = 10;
Integer offset = 0;

localeController.getCurrenciesUsingGETAsync(countryId, hateoasMode, limit, offset).thenAccept(result -> {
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


# Get Languages Using GET

Get all supported languages

```java
CompletableFuture<LanguagesResponse> getLanguagesUsingGETAsync(
    final Boolean hateoasMode,
    final Integer limit,
    final Integer offset)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `hateoasMode` | `Boolean` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `limit` | `Integer` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `Integer` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |

## Response Type

[`LanguagesResponse`](../../doc/models/languages-response.md)

## Example Usage

```java
Boolean hateoasMode = true;
Integer limit = 10;
Integer offset = 0;

localeController.getLanguagesUsingGETAsync(hateoasMode, limit, offset).thenAccept(result -> {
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


# Get Locales Using GET

Get all known locales

```java
CompletableFuture<LocalesResponse> getLocalesUsingGETAsync(
    final Boolean hateoasMode,
    final Integer limit,
    final Integer offset)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `hateoasMode` | `Boolean` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `limit` | `Integer` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `Integer` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |

## Response Type

[`LocalesResponse`](../../doc/models/locales-response.md)

## Example Usage

```java
Boolean hateoasMode = true;
Integer limit = 10;
Integer offset = 0;

localeController.getLocalesUsingGETAsync(hateoasMode, limit, offset).thenAccept(result -> {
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


# Get Timezones Using GET

Get all known time-zones

```java
CompletableFuture<TimeZonesResponse> getTimezonesUsingGETAsync(
    final Boolean hateoasMode,
    final Integer limit,
    final Integer offset)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `hateoasMode` | `Boolean` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `limit` | `Integer` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `Integer` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |

## Response Type

[`TimeZonesResponse`](../../doc/models/time-zones-response.md)

## Example Usage

```java
Boolean hateoasMode = true;
Integer limit = 10;
Integer offset = 0;

localeController.getTimezonesUsingGETAsync(hateoasMode, limit, offset).thenAccept(result -> {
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


# Get Time Zone Using GET

Get time-zone

```java
CompletableFuture<TimeZoneResponse> getTimeZoneUsingGETAsync(
    final String zoneId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `zoneId` | `String` | Template, Required | A time-zone id |

## Response Type

[`TimeZoneResponse`](../../doc/models/time-zone-response.md)

## Example Usage

```java
String zoneId = "zoneId8";

localeController.getTimeZoneUsingGETAsync(zoneId).thenAccept(result -> {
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


# Get Time Zone Date Time Using GET

Get time-zone date-time

```java
CompletableFuture<DateTimeResponse> getTimeZoneDateTimeUsingGETAsync(
    final String zoneId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `zoneId` | `String` | Template, Required | A time-zone id |

## Response Type

[`DateTimeResponse`](../../doc/models/date-time-response.md)

## Example Usage

```java
String zoneId = "zoneId8";

localeController.getTimeZoneDateTimeUsingGETAsync(zoneId).thenAccept(result -> {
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


# Get Time Zone Time Using GET

Get time-zone time

```java
CompletableFuture<TimeResponse> getTimeZoneTimeUsingGETAsync(
    final String zoneId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `zoneId` | `String` | Template, Required | A time-zone id |

## Response Type

[`TimeResponse`](../../doc/models/time-response.md)

## Example Usage

```java
String zoneId = "zoneId8";

localeController.getTimeZoneTimeUsingGETAsync(zoneId).thenAccept(result -> {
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

