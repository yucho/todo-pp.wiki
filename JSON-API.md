Employ strict [JSend](https://github.com/omniti-labs/jsend) API, as befits a simple web app.

## Success (HTTP Status Code 200's)
Required top-level keys: `status`, `data`
##### index
```JavaScript
{
  status: "success",
  data: [
    { doc1 }, { doc2 }, //...
  ]
}
```

##### create, show, update
```JavaScript
{
  status: "success",
  data: {
    doc
  }
}
```

##### delete
```JavaScript
{
  status: "success",
  data: null
}
```

## Fail (400’s)
Required top-level keys: `status`, `data`

```JavaScript
{
  status: "fail"
  data: {
    path1: {
      name: "Error1Name",
      message: "error message 1"
    },
    path2: {
      name: "Error2Name",
      message: "error message 2"
    }
  }
}
```

##### Unauthorized (401)
```JavaScript
{
  status: "fail"
  data: "Unauthorized"
}
```

## Errors (500’s)
Required top-level keys: `status`, `message`

##### Informative error
```JavaScript
{
    "status" : "error",
    "message" : "Unable to communicate with database"
}
```

##### Sensitive internal server error
```JavaScript
{
    "status": "error",
    "message": "Something went wrong"
}
```
