# GET `/compatibility`

* Responds with true or false, depending if the specified app version is compatible with the current version of the API
* This endpoint is used to verify if the phone app requires an update or not.

```
//Request endpoint

GET /compatibility?version=<app_version>`
```
```Javascript
// possible responses

//either
{
  compatible: true
}

//or
{
  compatible: false
}
```

