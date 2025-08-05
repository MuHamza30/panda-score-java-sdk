
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| bearerTokenCredentials | [`BearerTokenCredentials`](auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |
| queryTokenCredentials | [`QueryTokenCredentials`](auth/custom-query-parameter.md) | The Credentials Setter for Custom Query Parameter |

The API client can be initialized as follows:

```java
import co.pandascore.api.PandaScoreRESTAPIForAllVideogamesClient;
import co.pandascore.api.authentication.BearerTokenModel;
import co.pandascore.api.authentication.QueryTokenModel;
import co.pandascore.api.exceptions.ApiException;
import java.io.IOException;

PandaScoreRESTAPIForAllVideogamesClient client = new PandaScoreRESTAPIForAllVideogamesClient.Builder()
    .httpClientConfig(configBuilder -> configBuilder
            .timeout(0))
    .bearerTokenCredentials(new BearerTokenModel.Builder(
            "AccessToken"
        )
        .build())
    .queryTokenCredentials(new QueryTokenModel.Builder(
            "token"
        )
        .build())
    .build();
```

## PandaScore REST API for All VideogamesClient Class

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

### Controllers

| Name | Description | Return Type |
|  --- | --- | --- |
| `getIncidentsController()` | Provides access to Incidents controller. | `IncidentsController` |
| `getLeaguesController()` | Provides access to Leagues controller. | `LeaguesController` |
| `getMatchesController()` | Provides access to Matches controller. | `MatchesController` |
| `getPlayersController()` | Provides access to Players controller. | `PlayersController` |
| `getSeriesController()` | Provides access to Series controller. | `SeriesController` |
| `getTeamsController()` | Provides access to Teams controller. | `TeamsController` |
| `getTournamentsController()` | Provides access to Tournaments controller. | `TournamentsController` |
| `getVideogamesController()` | Provides access to Videogames controller. | `VideogamesController` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `shutdown()` | Shutdown the underlying HttpClient instance. | `void` |
| `getEnvironment()` | Current API environment. | `Environment` |
| `getHttpClient()` | The HTTP Client instance to use for making HTTP requests. | `HttpClient` |
| `getHttpClientConfig()` | Http Client Configuration instance. | [`ReadonlyHttpClientConfiguration`](../doc/http-client-configuration.md) |
| `getBearerTokenCredentials()` | The credentials to use with BearerToken. | [`BearerTokenCredentials`](auth/oauth-2-bearer-token.md) |
| `getQueryTokenCredentials()` | The credentials to use with QueryToken. | [`QueryTokenCredentials`](auth/custom-query-parameter.md) |
| `getBaseUri(Server server)` | Get base URI by current environment | `String` |
| `getBaseUri()` | Get base URI by current environment | `String` |

