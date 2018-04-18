# Scale of Belief API

[View the API in the Swagger editor](http://editor.swagger.io/?url=https://raw.githubusercontent.com/CruGlobal/scale-of-belief-lambda/master/api/scale-of-belief.yml)

## Auth
Each endpoint, with the exception of the `/login` endpoint, requires authorization in one of two forms. For back-end systems, such as AEM, they should pass in a header called `X-Api-Key` with their system API key as the value. For the [Admin UI](https://github.com/CruGlobal/scale-of-belief-web), it passes in the specific user's information via a JWT sent in with the `Authorization` header. This takes the form of `Authorization: Bearer {jwt}`.

## Scores
[Score](https://github.com/CruGlobal/scale-of-belief-lambda/wiki/Score)

[Scores](https://github.com/CruGlobal/scale-of-belief-lambda/wiki/Scores)

## Content
[Content](https://github.com/CruGlobal/scale-of-belief-lambda/wiki/Content)

## Users
[API User](https://github.com/CruGlobal/scale-of-belief-lambda/wiki/API-User)

[API Users](https://github.com/CruGlobal/scale-of-belief-lambda/wiki/API-Users)

## Login
[Login](https://github.com/CruGlobal/scale-of-belief-lambda/wiki/Login)