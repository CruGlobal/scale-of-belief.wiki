# Scores

## GET
Retrieves the content scores of all URIs with the given URI as a prefix.

### Request
````
/scores?uri=http://some.uri.com
````

**Headers**

Name            | Value            | Condition
--------------- | ---------------- | ----------
Authorization   | Bearer `<token>` | Admin UI
X-Api-Key       | `<api-key>`      | Trusted servers

### Response
If there are no results, it returns an empty array.

**200**
````
[
  {
    uri: "http://some.uri.com"
    score: {
      unaware: 2,
      curious: 3,
      follower: 1,
      guide: 4,
      confidence: 35
    }
  },
  {
    uri: "http://some.uri.com/some/path"
    score: {
      unaware: 1,
      curious: 3,
      follower: 1,
      guide: 5,
      confidence: 50
    }
  },
  {
    uri: "http://some.uri.com/another/path"
    score: {
      unaware: 5,
      curious: 2,
      follower: 1,
      guide: 3,
      confidence: 95
    }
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