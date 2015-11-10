# GET /rankings

* Responds with a 401 if unauthorized
* Responds with a maximum of 11 rankings around the authenticated user, from the requested leaderboard, 5 above, the user themselves and 5 bellow the user.
* It includes user information with the response.

```Javascript
// request format
{
  type: <'everyone'|'state'|'friends'>
}
```

```Javascript
// response format
data: [{
  id:               /*ranking_id*/,
  type: 'rankings',
  attributes: {
    rank:           /*rank*/,
    score:          /*score*/,
  },
  relationships: {
    user: { data: { id: /*user_id*/, type: 'users' } }
  }
}, /*once for each ranking*/],
included: [{
  id:                /*user_id*/,
  type: 'users',
  attributes: {
    email:           /*email*/,
    password:        /*password*/,
    first_name:      /*first_name*/,
    last_name:       /*last_name*/,
    state_code:      /*state_code*/,
    lat:             /*geographic latitude*/,
    lng:             /*geographic longitude*/,
    photo_thumb_url: /*thumbnail photo url*/,
    photo_large_url: /*full size photo url*/
  }
}, /*once for each user*/]
```