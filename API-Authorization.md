We authenticate by using the [`POST /oauth/tokens` endpoint](https://github.com/Bernie-2016/ground-game-api/wiki/API-Tokens#post-oauthtokens).

A successful authentication attempt will return an access token in the reply. 

To authorize further requests, this token needs to be added to the request headers. The header to add is

```
"HTTP_AUTHORIZATION": "Bearer <token_goes_here>"
```