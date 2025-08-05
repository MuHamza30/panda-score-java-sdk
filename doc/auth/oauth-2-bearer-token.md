
# OAuth 2 Bearer token



Documentation for accessing and setting credentials for BearerToken.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| AccessToken | `String` | The OAuth 2.0 Access Token to use for API requests. | `accessToken` | `getAccessToken()` |



**Note:** Auth credentials can be set using `bearerTokenCredentials` in the client builder and accessed through `getBearerTokenCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```java
import co.pandascore.api.PandaScoreRESTAPIForAllVideogamesClient;
import co.pandascore.api.authentication.BearerTokenModel;

PandaScoreRESTAPIForAllVideogamesClient client = new PandaScoreRESTAPIForAllVideogamesClient.Builder()
    .bearerTokenCredentials(new BearerTokenModel.Builder(
            "AccessToken"
        )
        .build())
    .build();
```


