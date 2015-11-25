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
      lat: <geographic_latitude>,
      lng: <geographic_longitude>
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
      lat: <geographic_latitude>,
      lng: <geographic_longitude>,
      photo_thumb_url: <thumbnail_photo_url>,
      photo_large_url: <full_size_photo_url>
    },
    relationships: {
      visits: [/*array with elements formatted as*/ { data: { id: <visit_id>, type: 'visits' } }],
      followers: [/*array with elements formatted as*/ { data: { id: <user_id>, type: 'users' } }],
      following: [/*array with elements formatted as*/ { data: { id: <user_id>, type: 'users' } }],
    }
  }
}
```
You need one of `email` or `facebook_access_token` and `facebook_id`


* NOTE: The intended flow in the process of registering a user through their Facebook account is as follows:
  * Use whichever Facebook SDK or API is available on the client to login to Facebook.
  * Use Facebook details to fill in the new user details, optionally allow the user to modify that information
  * Post those details to `POST /users` when the user submits
  * Use the response data to create a token creation request and post it to `/oauth/tokens` to log in.

# `PATCH /users/me`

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
      lat: <geographic_latitude>,
      lng: <geographic_longitude>,
      base_64_photo_data: <user_photo_base64_encoded>
    } 
  }
}
```

* Responds in the same format as the `POST /users` endpoint.
* Responds with a **401** if unauthorized

# `GET /users/:id`

* Retrieves a user by `id`. 
* Responds in the same format as the `POST /users` endpoint.
* It does not require authentication.

# `GET /users/me`

* Retrieves the currently logged in user.
* Responds in the same format as the `POST /users` endpoint. 
* Responds with a **401** if not authorized.