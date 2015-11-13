# POST /devices

* Requires authentication, returns **401** if unauthenticated
* Used to update or a assign a new device to the current user. Devices are used to send notifications to users.

```Javascript
//request format
data: {
  id: <device_id>,
  type: 'devices',
  attributes: {
    token: <device_token>,
    enabled: <true|false>,
    platform: <'Android'|'iOS'>
  }
}
```

* `Id` should not be present if it's a new device.
* Returns the created or updated device.

```Javascript
//response format
data: {
  id: <device_id>,
  type: 'devices',
  attributes: {
    token: <device_token>,
    enabled: <true|false>,
    platform: <'Android'|'iOS'>
  },
  relationships: {
    user: { data: { id: <user_id>, type: 'users' } }
  }
}
```