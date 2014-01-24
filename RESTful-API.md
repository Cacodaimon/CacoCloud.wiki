**This is a uncomplete draft!**

# RESTful API

The CacoCloud backend is a rich RESTful API providing all functionality needed for the AngularJS based frontend and further frontends like a Android or iOS Client&hellip;Existing fribi.js based tests ensures the backward compatibility.

## Authentication 
The API uses [Basic access authentication](http://en.wikipedia.org/wiki/Basic_access_authentication) which makes accessing the API as easy as possible, but it this means you should run CacoCLoud only with [HTTPS](http://en.wikipedia.org/wiki/HTTP_Secure)!

## Versioning
The current api version is **1**, each example request in this document is build against version 1.

## Response
Each API response is a JSON document...

## bookmark
GET api/1/bookmark
POST api/1/bookmark
GET api/1/bookmark/:id
PUT api/1/bookmark/:id
DELETE api/1/bookmark/:id
## feed
&hellip;
## config
&hellip;
## password
&hellip;
## mail
&hellip;