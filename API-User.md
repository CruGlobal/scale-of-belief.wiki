# API User

## GET
Returns a single API user for the given GUID
### Request
````
/api-user?guid={some-guid}
````
### Response
**200**

Typical user
````
{
  guid: "123a4bcd-5678-e901-2fg3-45678h9i0jkl"
  api_pattern: [
    ".*some.uri.com.*"
  ],
  contact_email: "some.email@mine.com"
  type: ""
}
````
Super user
````
{
  guid: "123a4bcd-5678-e901-2fg3-45678h9i0jkl"
  api_pattern: [
    ".*"
  ],
  contact_email: "some.email@mine.com"
  type: "super"
}
````
## POST
Creates a new API user, or Updates an existing API user.
### Request
````
{
  guid: "123a4bcd-5678-e901-2fg3-45678h9i0jkl"
  api_pattern: [
    ".*some.uri.com.*"
  ],
  contact_email: "some.email@mine.com"
  type: ""
}
````
### Response
**200**
````
{
  guid: "123a4bcd-5678-e901-2fg3-45678h9i0jkl"
  api_pattern: [
    ".*some.uri.com.*"
  ],
  contact_email: "some.email@mine.com"
  type: ""
}
````

## Error Responses
**400**
````
Bad Data.
````
**404**
````
{
  message: 'Not Found'
}
````
**401**
````
{
  message: 'Unauthorized'
}
````
**500**
````
{
  message: 'Internal Server Error'
}
````