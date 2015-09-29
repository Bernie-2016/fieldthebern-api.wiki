# Tokens endpoint

## `POST /oauth/tokens`

Used to log in as a regular user, or to both login and register as a Facebook user.

### Data payload to login as a regular user: 

```Javascript
{
  grant_type: 'password', // this is fixed
  username: 'user@mail.com',
  password: 'somepassword'
}
```

Example response: 
```Javascript
{
  access_token='331afce6d4d9d71350a2c52d1050a271e9d95346403037bf95ba3ab268b499b7',
  expires_in=7200,
  token_type='bearer',
  user_id='455',
  created_at=1443510836
}
```

Property names are part of the standard format for `password` grant type, which is why the name of the property is `username` and not `email`.

### Data payload to login and/or register as a facebook user:

```Javascript
{
  facebook_auth_code: 'facebook-oauth-code-goes-here'
}
```

Example response: 

```Javascript
{
  access_token='331afce6d4d9d71350a2c52d1050a271e9d95346403037bf95ba3ab268b499b7',
  expires_in=7200,
  token_type='bearer',
  user_id='455'
}
```

# Users endpoint

## `POST /users`

Creates a new user. Suppored data format at the moment is 

```Javascript
{
  email: 'user@mail.com',
  password: 'somepassword'
}
```

The user is rendered back as a response, once successfully created.