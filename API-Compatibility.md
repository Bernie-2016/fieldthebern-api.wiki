# GET `/compatibility?version=<app_version>`

* Responds with true or false, depending if the specified app_version is compatible with the current version of the API
* This endpoint is used to verify if the phone app requires an update or not.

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

