**This is a uncomplete draft!**

# RESTful API

The CacoCloud backend is a rich RESTful API providing all functionality needed for the AngularJS based frontend and further frontends like a Android or iOS Client&hellip;Existing fribi.js based tests ensures the backward compatibility.

## Authentication 
The API uses [Basic access authentication](http://en.wikipedia.org/wiki/Basic_access_authentication) which makes accessing the API as easy as possible, but it this means you should run CacoCLoud only with [HTTPS](http://en.wikipedia.org/wiki/HTTP_Secure)!

## Versioning
The current api version is **1**, each example request in this document is build against version 1.

## JSON
The API speaks JSON, requests with payload like POST or PUT and each REQUEST is a JSON document.
Each response has the same structure, the status field is equal to the HTTP status code, the response property contains the response object or array:

```
{
  "status": 200,
  "response": …
}
``` 

## bookmark
**GET api/1/bookmark**

```
{
  "status": 200,
  "response": [
    {"url": "https:\/\/github.com/Cacodaimon/CacoCloud", "name": "Cacodaimon/CacoCloud", "date": 1390523848, "id": 1},
    {"url": "http:\/\/www.cacodaemon.de", "name": "Cacomania", "date": 1390524132, "id": 2},
  ]
}
```

**POST api/1/bookmark**

**GET api/1/bookmark/:id**

Example request `api/1/bookmark/1`:


```
{
  "status": 200,
  "response": { 
    "url": "https:\/\/github.com/Cacodaimon/CacoCloud",
    "name": "Cacodaimon/CacoCloud",
    "date": 1390523848,
    "id": 1
  }
}
``` 

**PUT api/1/bookmark/:id**

**DELETE api/1/bookmark/:id**

## feed
&hellip;
## config
&hellip;
## password
&hellip;
## mail
&hellip;