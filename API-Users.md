# API Users
## GET
Returns all of the API users in the system.
### Request
````
/api-users
````
**Headers**

Name            | Value            | Condition
--------------- | ---------------- | ----------
Authorization   | Bearer `<token>` | Admin UI
X-Api-Key       | `<api-key>`      | Trusted servers (this is supported, but likely won't be used)

### Response
**200**
````
[
  {
    guid: "123a4bcd-5678-e901-2fg3-45678h9i0jkl"
    api_pattern: [
      ".*some.url.com.*"
    ],
    contact_email: "some.name@email.com"
    type: ""
  },
  {
    guid: "234a5bcd-6789-e012-3fg4-56789h0i1jkl"
    api_pattern: [
      ".*"
    ],
    contact_email: "some.admin@email.com"
    type: "super"
  }
]
````

## Error Responses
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