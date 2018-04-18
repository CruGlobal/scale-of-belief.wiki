# Login
This resource is used by the Admin UI to login with The Key. Specifically, the Admin UI will hit this resource to transform a CAS service ticket into a JWT for use on all of the other resources.

## GET
This endpoint was created primarily for testing purposes, but also serves as an endpoint to use as the service URL with The Key.

### Request
````
/login?ticket={service-ticket}
````
### Response
This just calls the `POST` method of the same resource.

## POST

### Request
````
/login
````

**Request Body**
````
{
  ticket: "ST-1234abcd"
}
````
### Response
**200**
````
"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.XbPfbIHMI6arZ3Y922BhjWgQzWXcXNrz0ogtVhfEd2o"
````

**JWT Format**
````
{
  guid: "123a4bcd-5678-e901-2fg3-45678h9i0jkl"
  iat: 1522075863
}
````

## Error Responses
**401**
````
{
  message: 'Unauthorized'
}
````