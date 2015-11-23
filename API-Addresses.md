# `GET /addresses`
* Responds with **401** if unauthenticated
* Behaves in one of two possible ways, depending on the format of the request data
  * It can retrieve a list of addresses within the specified `radius` of the user.
  * It can retrieve a single address based on search parameters.

## Fetching a list of addresses within a radius of a location

Request URL params
```
latitude=latitude
longitude=longitude
radius=distance_from_location_in_meters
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
    state_code: <state_code>,
    zip_code: <zip_code>,
    visited_at: <time_and_date_of_the_last_visit_made_to_this_address>,
    best_canvass_response: <most_supportive_canvass_response_value_for_this_address>,
    last_canvass_response: <last_canvass_response_value_for_this_address>
    //see note
  }
}, /*repeat for each address*/]
```

**NOTE:** `best_canvass_response` and `last_canvass_response` respond with `not_yet_visited` and `unknown` respectively when the address hasn't been canvassed previously.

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
    state_code: <state_code>,
    zip_code: <zip_code>,
    visited_at: <time_and_date_of_the_last_visit_made_to_this_address>,
    best_canvass_response: <most_supportive_canvass_response_value_for_this_address>,
    last_canvass_response: <last_canvass_response_value_for_this_address>
  }
}
```

* Responds with different errors, depending on the issue, if no address is matched by parameters
  * **404** if address is verified and exists in the real world, but is not present in the database
  * **400** if address cannot be verified as existing

404 example response:
```
{"errors":[{
    "id":"ADDRESS_UNMATCHED",
    "title":"Address unmatched",
    "detail":"The requested address does not exist in the database.",
    "status":404}]
}
```
400 example response:
```
{"errors":[{
    "id":"EASYPOST_ADDRESS_VERIFICATION_ERROR",
    "title":"Unable to verify address",
    "detail":"The address you entered was found but more information is needed....",
    "status":400}]
}
```