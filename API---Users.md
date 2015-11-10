# `POST /users`

* Creates a new user

```Javascript
// request format
{
  data: { 
    attributes: {
      email: <email>,
      password: <password>,
      first_name: <first_name>,
      last_name: <last_name>,
      state_code: <state_code>,
      lat: <geographic latitude>,
      lng: <geographic longitude>
    } 
  }
}
```

* The user is returned in the response, once successfully created:

```Javascript
// response format
{
  data: { 
    id: <user_id>,
    type: 'users',
    attributes: {
      email: <email>,
      password: <password>,
      first_name: <first_name>,
      last_name: <last_name>,
      state_code: <state_code>,
      lat: <geographic latitude>,
      lng: <geographic longitude>,
      photo_thumb_url: <thumbnail photo url>,
      photo_large_url: <full size photo url>
    },
    relationships: {
      visits: [<array with elements formatted as { data: { id: <visit_id>, type: 'visits' } }>],
      followers: [<array with elements formatted as { data: { id: <user_id>, type: 'users' } }>],
      following: [<array with elements formatted as { data: { id: <user_id>, type: 'users' } }>],
    }
  }
}
```

# `POST /users/me`

* Used for updating the currently logged in user. Using this endpoint, the logged in user can update their profile. 
* Only certain user attributes can be updated, so the request object should look like:

```Javascript
{
  data: { 
    attributes: {
      email: <email>,
      password: <password>,
      first_name: <first_name>,
      last_name: <last_name>,
      state_code: <state_code>,
      lat: <geographic latitude>,
      lng: <geographic longitude>,
      base_64_photo_data: <user photo, base64 encoded>
    } 
  }
}
```

* Responds in the same format as the `POST /users` endpoint.
* Responds with a 401 if unauthorized

# `GET /users/:id`

* Retrieves a user by id. 
* Responds in the same format as the `POST /users` endpoint.
* It does not require authentication.

# `GET /users/me`

* Retrieves the currently logged in user.
* Responds in the same format as the `POST /users` endpoint. 
* Responds with a 401 if not authorized.