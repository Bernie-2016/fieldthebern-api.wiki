# `POST /oauth/token`

Used to log in as a regular user, or to both login and register as a Facebook user.

## Logging in as regular user 

```Javascript
// request format 
// application/x-www-form-urlencoded; charset=utf-8

grant_type: 'password'
username: <user_email>,
password: <user_password>

```

```Javascript
// response format
{
  access_token: <token_string>,
  expires_in: <time_in_seconds>,
  token_type: 'bearer',
  user_id: <user_id>,
  created_at: <time_of_creation_as_integer>
}
```
## Logging in or registering as facebook user

* The request format is the same for both logging in and registering

```Javascript
// request format
{
  username: 'facebook',
  password: <facebook_access_token>
}
```

* If the user already exists, then they will simply be logged in. 
* If not, they will be registered and logged in. 
* Facebook account details such as first/last name will be used to fill in the new user details.

```Javascript
// response format
{
  access_token: <token_string>,
  expires_in: <time_in_seconds>,
  token_type: 'bearer',
  user_id: <user_id>
}
```