# `GET /ping`

* Used to test the health of the API connection
* Responds differently based on the request having an authorization header or not

```Javascript
//authenticated response
{
  ping: <current_user_email>
}

//unauthenticated response
{
  ping: 'Pong!'
}
```