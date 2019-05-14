# Quick Start using the API with Postman

POST /login

Add the following JSON code as Raw Body in the request
```
{
    "user": {
        "email": "admin@test.com",
        "password": "password"
    }
}
```

Copy the returning token, and add it to the `Authorization` tab as a `Bearer Token`.

You should be able to use all of the actions available in the API. For more information on the possible actions we can do, please refer to the indepth resources pages.