# `POST /users`

Creates a new user. Suppored data format at the moment is 

```Javascript
{
  email: 'user@mail.com',
  password: 'somepassword'
}
```

The user is rendered back as a response, once successfully created.