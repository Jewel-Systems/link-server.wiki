# Endpoint Structure

Endpoints are in this form unless stated otherwise:

domain/link/resource

Part                | Description
--------------------|-----------------------
domain              | Server's location or domain
link                | just "link", to differentiate other views server may give in future
resource            | the RESTful resource referred to

Example, if the server is hosted at `mac.tackout`, then to create a new user on the system, the full url to POST to may be:

`mac.tackout/link/storage`

But in the documentation below, we will just say **`POST`** `/store`

## Payload

+ Returned data will always be in JSON unless stated otherwise. 
+ Dates are in ISO 8601 format with UTC tz, e.g.: `2016-07-01T03:04:01Z`
+ Feel free to give dates in ISO8601 with any timezone, e.g.: `2016-07-01T05:04:01+0200`

The payload follows this structure:

### Successful request

```javascript
{
  "success": true,
  "data": {
    /* Application-specific data would go here. */
  }
}
```

### Failed request

```javascript
{
  "success": false,
  "error": "An error occurred, this is what it was and why..."
}
```

So a consumer may simply check the success attribute to see whether their request was successful.
### Creating storage

**`POST`** `/storage/<id>`

```javascript

{
        /* any content that needs to be stored */
}
```

You will get back success.

```javascript
{
    "success" : true
}
```

### Getting storage

**`GET`** `/storage/<id>`

You will get back success.

```javascript
{
    /* any content that was stored */
}
```

### Machine Type

**`GET`** `/config`

You will get the type of machine that is being ran
```javascript
{
    "server": {
        "protocol": "http",
        "location": "steve.zanity.net",
        "port": 53455
    },
    "errors": {
        "404": "404.html"
    },
    "machine": {
        "type": "late"
    }
}
```