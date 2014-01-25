A **key** for en- and decrypting the passwords has to be provided with each request, in this example the key is **zxcvbn**.

## GET api/1/password/:key

> Get all passwords.

**Example request** `api/1/password/zxcvbn`

**Example response**

```
{
  "status": 200,
  "response": [
    {
        "name":     "My social network password",
        "user":     "MyUserName",
        "password": "MyEncryptedSecretPassword",
        "id":       1 
    },
    {
        "name":     "My GitHub password",
        "user":     "MyGitHubUserName",
        "password": "MyEncryptedSecretPassword",
        "id":       2  
    },
  ]
}
```

## POST api/1/password/:key

> Create a password

**Example request** `api/1/password/zxcvbn`

```
{
  "name":     "MyFancyWebmailProvider",
  "url":      "http:\/\/myfancewebmail.com"
  "email":    "i@myfancewebmail.com"
  "password": "zxcvbn111"
}
```

**Example response**

```
{
  "status": 201,
  "response": 3 /*Id of newly added password*/
}
```

## GET api/1/password/:key/:id

> Get a password by its id

**Example request** `api/1/password/zxcvbn/3`

**Example response**

```
{
  "status": 200,
  "response": {
    "name":     "MyFancyWebmailProvider",
    "url":      "http:\/\/myfancewebmail.com"
    "email":    "i@myfancewebmail.com"
    "password": "zxcvbn111"
  }
}
``` 

## PUT api/1/password/:key/:id

> Edit a password specified by its id

**Example request** `api/1/password/zxcvbn/3`

```
{
    "name":     "MyFancyWebmailProvider",
    "url":      "http:\/\/myfancewebmail.com"
    "email":    "i@myfancewebmail.com"
    "password": "MyNewPassword"
  }
```

**Example response**

```
{
  "status": 200,
  "response": 3
}
```

## DELETE api/1/password/:key/:id

> Delete a password specified by its id

**Example request** `api/1/password/zxcvbn/3`

**Example response**

```
{
  "status": 200,
  "response": 3
}
```