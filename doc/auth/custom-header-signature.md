
# Custom Header Signature



Documentation for accessing and setting credentials for UserSecurity.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| x-rapidapi-key | `String` | - | `xRapidapiKey` | `getXRapidapiKey()` |



**Note:** Auth credentials can be set using `customHeaderAuthenticationCredentials` in the client builder and accessed through `getCustomHeaderAuthenticationCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```java
import com.rapidapi.p.wftgeodb.GeoDBCitiesAPIClient;
import com.rapidapi.p.wftgeodb.authentication.CustomHeaderAuthenticationModel;

GeoDBCitiesAPIClient client = new GeoDBCitiesAPIClient.Builder()
    .customHeaderAuthenticationCredentials(new CustomHeaderAuthenticationModel.Builder(
            "x-rapidapi-key"
        )
        .build())
    .build();
```


