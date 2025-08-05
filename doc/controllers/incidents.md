# Incidents

```java
IncidentsController incidentsController = client.getIncidentsController();
```

## Class Name

`IncidentsController`

## Methods

* [Get Additions](../../doc/controllers/incidents.md#get-additions)
* [Get Changes](../../doc/controllers/incidents.md#get-changes)
* [Get Deletions](../../doc/controllers/incidents.md#get-deletions)
* [Get Incidents](../../doc/controllers/incidents.md#get-incidents)


# Get Additions

Get the latest additions.

This endpoint only shows unchanged objects.

```java
CompletableFuture<List<NonDeletionIncident>> getAdditionsAsync(
    final GetAdditionsPage page,
    final Integer perPage,
    final List<IncidentTypeEnum> type,
    final LocalDateTime since,
    final List<VideogameIDOrSlug> videogame)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | [`GetAdditionsPage`](../../doc/models/containers/get-additions-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |
| `type` | [`List<IncidentTypeEnum>`](../../doc/models/incident-type-enum.md) | Query, Optional | Filter by result type(s)<br><br>**Constraints**: *Minimum Items*: `1` |
| `since` | `LocalDateTime` | Query, Optional | Filter out older results |
| `videogame` | [`List<VideogameIDOrSlug>`](../../doc/models/containers/videogame-id-or-slug.md) | Query, Optional | A videogame ID or slug<br><br>**Constraints**: *Minimum Items*: `1` |

## Response Type

[`List<NonDeletionIncident>`](../../doc/models/containers/non-deletion-incident.md)

## Example Usage

```java
GetAdditionsPage page = GetAdditionsPage.fromNumber(
    1
);
Integer perPage = 5;
incidentsController.getAdditionsAsync(page, perPage, null, null, null).thenAccept(result -> {
    // TODO success callback handler
    result.forEach(i -> i.match(new NonDeletionIncident.Cases<Void>() {
        @Override
        public Void incidentOfTypeLeague(IncidentOfTypeLeague incidentOfTypeLeague) {
            System.out.println(incidentOfTypeLeague);
            return null;
        }

        @Override
        public Void incidentOfTypeMatch(IncidentOfTypeMatch incidentOfTypeMatch) {
            System.out.println(incidentOfTypeMatch);
            return null;
        }

        @Override
        public Void incidentOfTypePlayer(IncidentOfTypePlayer incidentOfTypePlayer) {
            System.out.println(incidentOfTypePlayer);
            return null;
        }

        @Override
        public Void incidentOfTypeSerie(IncidentOfTypeSerie incidentOfTypeSerie) {
            System.out.println(incidentOfTypeSerie);
            return null;
        }

        @Override
        public Void incidentOfTypeTeam(IncidentOfTypeTeam incidentOfTypeTeam) {
            System.out.println(incidentOfTypeTeam);
            return null;
        }

        @Override
        public Void incidentOfTypeTournament(IncidentOfTypeTournament incidentOfTypeTournament) {
            System.out.println(incidentOfTypeTournament);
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


# Get Changes

Get the latest updates.

This endpoint only provides the latest change for an object. It does not keep track of previous changes.

```java
CompletableFuture<List<Incident>> getChangesAsync(
    final GetChangesPage page,
    final Integer perPage,
    final List<IncidentTypeEnum> type,
    final LocalDateTime since,
    final List<VideogameIDOrSlug> videogame)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | [`GetChangesPage`](../../doc/models/containers/get-changes-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |
| `type` | [`List<IncidentTypeEnum>`](../../doc/models/incident-type-enum.md) | Query, Optional | Filter by result type(s)<br><br>**Constraints**: *Minimum Items*: `1` |
| `since` | `LocalDateTime` | Query, Optional | Filter out older results |
| `videogame` | [`List<VideogameIDOrSlug>`](../../doc/models/containers/videogame-id-or-slug.md) | Query, Optional | A videogame ID or slug<br><br>**Constraints**: *Minimum Items*: `1` |

## Response Type

[`List<Incident>`](../../doc/models/containers/incident.md)

## Example Usage

```java
GetChangesPage page = GetChangesPage.fromNumber(
    1
);
Integer perPage = 5;
incidentsController.getChangesAsync(page, perPage, null, null, null).thenAccept(result -> {
    // TODO success callback handler
    result.forEach(i -> i.match(new Incident.Cases<Void>() {
        @Override
        public Void incidentOfTypeLeague(IncidentOfTypeLeague incidentOfTypeLeague) {
            System.out.println(incidentOfTypeLeague);
            return null;
        }

        @Override
        public Void incidentOfTypeMatch(IncidentOfTypeMatch incidentOfTypeMatch) {
            System.out.println(incidentOfTypeMatch);
            return null;
        }

        @Override
        public Void incidentOfTypePlayer(IncidentOfTypePlayer incidentOfTypePlayer) {
            System.out.println(incidentOfTypePlayer);
            return null;
        }

        @Override
        public Void incidentOfTypeSerie(IncidentOfTypeSerie incidentOfTypeSerie) {
            System.out.println(incidentOfTypeSerie);
            return null;
        }

        @Override
        public Void incidentOfTypeTeam(IncidentOfTypeTeam incidentOfTypeTeam) {
            System.out.println(incidentOfTypeTeam);
            return null;
        }

        @Override
        public Void incidentOfTypeTournament(IncidentOfTypeTournament incidentOfTypeTournament) {
            System.out.println(incidentOfTypeTournament);
            return null;
        }

        @Override
        public Void deletionIncident(DeletionIncident deletionIncident) {
            System.out.println(deletionIncident);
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


# Get Deletions

Get the latest deleted documents

```java
CompletableFuture<List<DeletionIncident>> getDeletionsAsync(
    final GetDeletionsPage page,
    final Integer perPage,
    final List<IncidentTypeEnum> type,
    final LocalDateTime since,
    final List<VideogameIDOrSlug> videogame)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | [`GetDeletionsPage`](../../doc/models/containers/get-deletions-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |
| `type` | [`List<IncidentTypeEnum>`](../../doc/models/incident-type-enum.md) | Query, Optional | Filter by result type(s)<br><br>**Constraints**: *Minimum Items*: `1` |
| `since` | `LocalDateTime` | Query, Optional | Filter out older results |
| `videogame` | [`List<VideogameIDOrSlug>`](../../doc/models/containers/videogame-id-or-slug.md) | Query, Optional | A videogame ID or slug<br><br>**Constraints**: *Minimum Items*: `1` |

## Response Type

[`List<DeletionIncident>`](../../doc/models/deletion-incident.md)

## Example Usage

```java
GetDeletionsPage page = GetDeletionsPage.fromNumber(
    1
);
Integer perPage = 5;
incidentsController.getDeletionsAsync(page, perPage, null, null, null).thenAccept(result -> {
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
    "change_type": "deletion",
    "id": 33734,
    "modified_at": "2021-04-21T10:52:56Z",
    "object": {
      "deleted_at": "2021-04-21T10:52:56Z",
      "reason": "Merged with 9638",
      "videogame_id": 4
    },
    "type": "player"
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


# Get Incidents

Get the latest updates and additions.

This endpoint only provides the latest incident for an object. It does not keep track of previous incidents.

```java
CompletableFuture<List<Incident>> getIncidentsAsync(
    final GetIncidentsPage page,
    final Integer perPage,
    final List<IncidentTypeEnum> type,
    final LocalDateTime since,
    final List<VideogameIDOrSlug> videogame)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | [`GetIncidentsPage`](../../doc/models/containers/get-incidents-page.md) | Query, Optional | This is a container for one-of cases. |
| `perPage` | `Integer` | Query, Optional | Equivalent to `page[size]`<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 100` |
| `type` | [`List<IncidentTypeEnum>`](../../doc/models/incident-type-enum.md) | Query, Optional | Filter by result type(s)<br><br>**Constraints**: *Minimum Items*: `1` |
| `since` | `LocalDateTime` | Query, Optional | Filter out older results |
| `videogame` | [`List<VideogameIDOrSlug>`](../../doc/models/containers/videogame-id-or-slug.md) | Query, Optional | A videogame ID or slug<br><br>**Constraints**: *Minimum Items*: `1` |

## Response Type

[`List<Incident>`](../../doc/models/containers/incident.md)

## Example Usage

```java
GetIncidentsPage page = GetIncidentsPage.fromNumber(
    1
);
Integer perPage = 5;
incidentsController.getIncidentsAsync(page, perPage, null, null, null).thenAccept(result -> {
    // TODO success callback handler
    result.forEach(i -> i.match(new Incident.Cases<Void>() {
        @Override
        public Void incidentOfTypeLeague(IncidentOfTypeLeague incidentOfTypeLeague) {
            System.out.println(incidentOfTypeLeague);
            return null;
        }

        @Override
        public Void incidentOfTypeMatch(IncidentOfTypeMatch incidentOfTypeMatch) {
            System.out.println(incidentOfTypeMatch);
            return null;
        }

        @Override
        public Void incidentOfTypePlayer(IncidentOfTypePlayer incidentOfTypePlayer) {
            System.out.println(incidentOfTypePlayer);
            return null;
        }

        @Override
        public Void incidentOfTypeSerie(IncidentOfTypeSerie incidentOfTypeSerie) {
            System.out.println(incidentOfTypeSerie);
            return null;
        }

        @Override
        public Void incidentOfTypeTeam(IncidentOfTypeTeam incidentOfTypeTeam) {
            System.out.println(incidentOfTypeTeam);
            return null;
        }

        @Override
        public Void incidentOfTypeTournament(IncidentOfTypeTournament incidentOfTypeTournament) {
            System.out.println(incidentOfTypeTournament);
            return null;
        }

        @Override
        public Void deletionIncident(DeletionIncident deletionIncident) {
            System.out.println(deletionIncident);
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

