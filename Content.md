# Content
The content endpoint is meant to return pages that have not been scored yet, but have had SnowPlow events already, for a given URI prefix.

## GET

### Request
````
/content?uri=http://some.uri.com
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
  "http://some.uri.com/unscored/1",
  "http://some.uri.com/unscored/2"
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