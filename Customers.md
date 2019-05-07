# Customers
### Customer attributes:
* id `integer`: unique identifier
* name `string`: name of the customer
* surname `string`: surname of the customer
* created_by `string`: id of the user that created the customer (IN PROGRESS)
* updated_by `string`: id of the user that updated the customer the last (IN PROGRESS)
* avatar `file`: avatar file of the customer. A default is set in case no avatar is provided when creating a new record

## GET /customers
Returns a list of all customers
Does not include the avatar file for the customer

## POST /customers
Creates a new customer with the params provided. 
Extra param `:avatar` which is a file upload can be included to add a new profile image for the customer.

## GET /customers/:id
Returns 

## PUT /customers/:id

## DELETE /customers/:id

