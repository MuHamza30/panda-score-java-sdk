
# Custom Query Parameter



Documentation for accessing and setting credentials for QueryToken.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| token | `String` | - | `token` | `getToken()` |



**Note:** Auth credentials can be set using `queryTokenCredentials` in the client builder and accessed through `getQueryTokenCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```java
import co.pandascore.api.PandaScoreRESTAPIForAllVideogamesClient;
import co.pandascore.api.authentication.QueryTokenModel;

PandaScoreRESTAPIForAllVideogamesClient client = new PandaScoreRESTAPIForAllVideogamesClient.Builder()
    .queryTokenCredentials(new QueryTokenModel.Builder(
            "token"
        )
        .build())
    .build();
```


