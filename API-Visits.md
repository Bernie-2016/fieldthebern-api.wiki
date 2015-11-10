# `POST /visits`

* Requires authentication, returns 401 if unauthenticated
* Registers a new visits to an address with a canvas result for people the user has talked to, etc.

```Javascript
// request format
{
  data: {
    attributes: {
      duration_sec: <duration_in_seconds>,
    },
    relationships: {
      // only once, and only if the user is visiting a previously known/visited address
      address: { data: { id: <address_id>, type: 'addresses' } }
      // once for each person that is already matched from the database, but needs to be updated
      person: { data: { id: <person_id>, type: 'people' } } 
    }
  },
  included: [
    // Data for a new or updated address. Id should not be specified if the address is new.
    {
      id: <address_id>
      type: 'addresses',
      attributes: {
        latitude: <latitude>,
        longitude: <longitude>,
        street_1: <street_1>,
        street_2: <street_2>,
        city: <city>,
        state_code: <state_code>,
        zip_code: <zip_code>,
        best_canvas_response: <see_note>
      }
    },
    // Data for each new or updated person. Id should not be specified if the person is new.
    {
      id: <person_id>,
      type: 'people',
      attributes: {
        first_name: <first_name>,
        last_name: <last_name>,
        email: <email>,
        phone: <phone>,
        preferred_contact_method: <'email'|'phone'>,
        previously_participated_in_caucus_or_primary: <true|false>,
        party_affiliation: <'Unknown'|'Unaffiliated'|'Undeclared'|'Democrat'|'Republican'|'Independent'>,
        canvas_response: <'Unknown'|'Asked to leave'|'Strongly for'|'Leaning for'|'Undecided'|'Leaning against'|'Strongly against'>
      }
    }
  ]
}
```

* **NOTE**. `best_canvas_response` can be set for address directly only if the user didn't manage to talk to anyone during their visit. It can only be set directly to the values `'Asked to leave'`, `'Not home'` and `'Not yet visited'`. In any other case, the API will set the addresses' `best_canvas_response` to the highest rated canvas response rating of people known to reside at that address.
