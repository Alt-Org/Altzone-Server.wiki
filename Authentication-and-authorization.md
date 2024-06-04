# Authentication and authorization

## Authentication
The authentication is a process of identifying by whom request is being made. In this API the profile username identifies the logged-in user.


### Logging-in
The logging-in process can be break down into multiple stages:

1. User is giving his username and password
2. The system (game or webpage) is sending the credentials to the API
3. API checks whenever these credentials are right or not
4. If the credentials are right the access token will be returned*, if not 401 error will be returned

*The response body will look as follows:

```
{
    "_id": "665df7026bf5b8f670569ea2", // Profile _id (not Player)
    "username": "user1",               // Profile username
    "__v": 0,                          // ignore this field
    "Player": {
        // User's Player data
    },
    "Clan": {
        // User's Clan data, if user belongs to any
    },
    "accessToken": "long_string",     // The access token for used for authentication
    "tokenExpires": 1720110389        // For how long the access token can be used (Unix timestamp)
}
``` 

### Access token
The access token is used for authentication. Basically it contains Profile username in encrypted form and the API can determine permission rules based on this username. For example, suppose only Clan admins can delete the Clan. In that case the API first checks whenever the User is an admin of the Clan being deleted and if he is, the Clan will be deleted. Permissions are applied to almost every endpoint of the API. This is why, almost always it is required to authenticate the logged-in user. The authentication can be done by adding Authorization header to the request with word "Bearer", following space and the access token given after successful logging-in:

```
"Authorization": "Bearer accessToken"
```

If the authentication is required, but the Authorization header is not provided the 401 error will be returned.

The access token is not permanent and may expire after some period of time. If the token is expired the 401 error will be returned.

Since the access token is used often, it does make sense to save it to the user's device and use it as a global variable across all system (game or webpage). The same thing can be done with its expiration timestamp.

There can be used different approaches to determine whenever the token is expired or not. Token can be checked on the start of the game and if it is expiring in one day user can be redirected to the login page. Here is a TS and C# code example on how it can be checked:

TS:
```
function isTokenExpired(tokenExpires: number) {
  const currentTime = Math.floor(Date.now() / 1000);
  return tokenExpires <= currentTime + 86400; // + seconds in one day
};
```

C#:
```
public bool IsTokenExpired(long tokenExpires)
{
  long currentTime = DateTimeOffset.UtcNow.ToUnixTimeSeconds();        
  return tokenExpires <= currentTime + 86400; // + seconds in one day
}
```

Also it is good to have a fallback mechanism for each request in case the 401 error is returned. For example also redirect user to the login page.