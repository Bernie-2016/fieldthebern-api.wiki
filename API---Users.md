# `POST /users`

Creates a new user. Suppored data format at the moment is 

```Javascript
{
  email: 'user@mail.com',
  password: 'somepassword'
}
```

The user is rendered back as a response, once successfully created.

# `POST /users/me`

Used for updating the currently logged in user. Using this endpoint, the logged in user can update their profile.

# `GET /users/:id`

# `GET /users/me`