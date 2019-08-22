Employ minimal [JSend](https://github.com/omniti-labs/jsend) API with slight customizations.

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
Required top-level keys: `status`, `data`, `message`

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
  },
  message: "failed message: error message 1, and error message 2"
  name: "ErrorName"
}
```

##### Unauthorized (401)
```JavaScript
{
  status: "fail"
  data: {},
  message: "Unauthorized"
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
