# `POST /visits`

* Requires authentication, returns **401** if unauthenticated
* Registers a new visits to an address with a canvass result for people the user has talked to, etc.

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
      people: [
        // once for each person that is already matched from the database, but needs to be updated
        { data: { id: <person_id>, type: 'people' } }
      ]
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
        best_canvass_response: <see_note>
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
        canvass_response: <'Unknown'|'Asked to leave'|'Strongly for'|'Leaning for'|'Undecided'|'Leaning against'|'Strongly against'>
      }
    }
  ]
}
```

* **NOTE**. `best_canvass_response` can be set for address directly only if the user didn't manage to talk to anyone during their visit. It can only be set directly to the values `'Asked to leave'`, `'Not home'` and `'Not yet visited'`. In any other case, the API will set the addresses' `best_canvass_response` to the highest rated canvass response rating of people known to reside at that address.

* It responds with the newly created visit, including a computed score.

```Javascript
// response format
{
  data: {
    attributes: {
      duration_sec: <duration_in_seconds>,
      total_points: <total_points>,
      created_at: <date_and_time_of_creation>
    },
    relationships: {
      // links the visit to the user who created it
      user: { data: { id: <user_id>, type: 'users' } }
      // tracks when and in what way the address was updated by the visit
      address_update: { data: { id: <address_update_id>, type: 'address_updates' } },
      // tracks the address that was updated
      address: { data: { id: <address_id>, type: 'addresses' } }
      // tracks when, in what way and which people were updated by the visit
      person_updates: { data: [
        // once for each updated or created person
        { id: <person_update_id>, type: 'person_updates' }
      ]}
      // tracks people updated by the visit
      people: { data: [
       // once for each updated or created person
       { id: <person_id>, type: 'people' }
      ],
      //tracks the associated score
      score: { data: { id: <score_id>, type: 'scores' } }
    }
  },
  included: [
    // Data for the associated score object.
    {
      id: <score_id>
      type: 'scores',
      attributes: {
        points_for_updates: <points_for_updates>,
        points_for_knock: <points_for_knock>
      },
      relationships: {
        visit: { data: { id: <visit_id>, type: 'visits' } }
      }
    }
  ]
}
```

* If the request fails for some reason, there will be an error response, depending on the reason:
  * **422** if there are incorrect values for some parameters, ex. `best_canvass_response` was set to an invalid value
  * **404** if there was an attempt to update a person or an address which does not exist (`id` was present, but no record with such `id` and type exists).
  * **403** if the user is attempting to visit the address too soon after the previous visit by them or another user.