# Customers
To access the customer endpoints, we first have to authenticate ourselves by adding the Authorization header with our user token.

### Customer attributes:
* id `integer`: unique identifier. Provided by default by rails
* name `string`: name of the customer
* surname `string`: surname of the customer
* created_by `string`: id of the user that created the customer (IN PROGRESS)
* updated_by `string`: id of the user that updated the customer the last (IN PROGRESS)
* created_at `datetime`: record creation timestamp. Provided by default by rails
* updated_at `datetime`: record latest modification timestamp. Provided by default by rails
* avatar `file`: avatar file of the customer. A default is set in case no avatar is provided when creating a new record

## GET /customers
Returns a list of all customers.\
Does not include the avatar file for the customer.

 ```
[
    {
        id: 1,
        "name": "name",
        "surname": "surname",
        "created_by": "1",
        "updated_by": "1",
        "created_at: "datetime",
        "updated_at: "datetime"
    },
    {
        id: 2,
        "name": "name",
        "surname": "surname",
        "created_by": "1",
        "updated_by": "1",
        "created_at: "datetime",
        "updated_at: "datetime"
    }
]
```

## POST /customers
Creates a new customer with the params provided. \
Extra param `:avatar` which is a file upload can be included to add a new profile image for the customer. \
The `created_by` field gets updated by the `id` of the `current_user`.

## GET /customers/:id
Returns all information regarding a particular customer, including the avatar url image. 
Json keys returned are `avatar` and `record`.

 ```
{
    "avatar": "http://localhost:3000/avatar_link...",
    "customer": {
        id: 1,
        "name": "name",
        "surname": "surname",
        "created_by": "1",
        "updated_by": "1",
        "created_at: "datetime",
        "updated_at: "datetime"
    }
}
```

## PATCH /customers/:id
Updates a customer data with the appropiate params. \
Includes as param `updated_by` using the `id` of the `current_user`.

## PUT /customers/:id
Replaces a customer data with a new object including the new appropiate params. \
Includes as param `updated_by` using the `id` of the `current_user`.

## DELETE /customers/:id
Deletes a selected customer from the database.
