# `GET /addresses`
* Responds with 401 if unauthenticated
* Behaves in one of two possible ways, depending on the format of the request data
  * It can retrieve a list of addresses within the specified radius of the user.
  * It can retrieve a single address based on search parameters.

## Fetching a list of addresses within a radius of a location

```Javascript
// request format
{
 latitude: <latitude>,
 longitude: <longitude>,
 radius: <distance from location in meters>
}
```

* It responds with a collection of addresses
```Javascript
// response format
[{
  id: <address_id>,
  type: 'addresses',
  attributes: {
    longitude: <longitude>,
    latitude: <latitude>,
    street_1: <street_1>,
    street_2: <street_2>,
    city: <city>,
    state_code: <state_code, 2 characters>,
    zip_code: <zip_code>,
    visited_at: <time and date of the last visit made to this address>,
    best_canvas_response: <most supportive canvas response value for this address>
  }
}, <repeat for each address>]
```

## Fetching a single address based on search parameters

```Javascript
// request format
{
  latitude: <latitude>,
  longitude: <longitude>,
  street_1: <street_1>,
  street_2: <street_2>,
  city: <city>,
  state_code: <state_code>,
  zip_code: <zip_code>
}
```

* Not all search parameters are required.
  * `latitude` and `longitude` are optional
  * At least one of the `street_` parameters is required
  * If there is no `zip_code`, both `city` and `state_code` are required.
  * If there is a `zip_code`, neither `city` nor `state_code` are required.

* Responds with a single address matched and retrieved from the database.

```Javascript
// response format
{
  id: <address_id>,
  type: 'addresses',
  attributes: {
    longitude: <longitude>,
    latitude: <latitude>,
    street_1: <street_1>,
    street_2: <street_2>,
    city: <city>,
    state_code: <state_code, 2 characters>,
    zip_code: <zip_code>,
    visited_at: <time and date of the last visit made to this address>,
    best_canvas_response: <most supportive canvas response value for this address>
  }
}
```

* Responds with different errors, depending on the issue, if no address is matched by parameters
  * 404 if address is verified and exists in the real world, but is not present in the database
  * 400 if address cannot be verified as existing