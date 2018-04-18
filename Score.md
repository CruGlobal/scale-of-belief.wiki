# Score

## GET
Retrieves the content score of a particular URI.

### Request
````
/score?uri=http://some.uri.com
````

**Headers**

Name            | Value            | Condition
--------------- | ---------------- | ----------
Authorization   | Bearer `<token>` | Admin UI
X-Api-Key       | `<api-key>`      | Trusted servers

### Response

**200**
````
{
  uri: "http://some.uri.com"
  score: {
    unaware: 2,
    curious: 3,
    follower: 1,
    guide: 4,
    confidence: 35
  }
}
````


## POST
The `POST` request is used for both Creating and Updating scores. The same input is used for both, and the same responses come back for each.
### Request
````
/score
````
**Headers**

Name            | Value            | Condition
--------------- | ---------------- | ----------
Content-Type    | application/json | 
Authorization   | Bearer `<token>` | Admin UI
X-Api-Key       | `<api-key>`      | Trusted servers

**Request Body**
````
{
  uri: "http://some.uri.com"
  score: {
    unaware: 2,
    curious: 3,
    follower: 1,
    guide: 4,
    confidence: 35
  }
}
````
### Response

**200**
````
{
  uri: "http://some.uri.com"
  score: {
    unaware: 2,
    curious: 3,
    follower: 1,
    guide: 4,
    confidence: 35
  }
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