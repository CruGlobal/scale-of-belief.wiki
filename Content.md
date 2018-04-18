# Content
The content endpoint is meant to return pages that have not been scored yet, but have had SnowPlow events already, for a given URI prefix.

## GET

### Request
````
/content?uri=http://some.uri.com
````
### Response
````
[
  "http://some.uri.com/unscored/1",
  "http://some.uri.com/unscored/2"
]
````

## Error Responses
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