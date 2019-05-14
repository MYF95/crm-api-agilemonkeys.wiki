# Using Postman
We are currently using Postman to check and test any requests to our API. \
Here we will add some tips or frequently asked questions regarding how to test certain endpoints.

## Making requests by sending JSON parameter
To be able to send JSON as a paremeter, we need to add inside the body tab of the request a raw body, and select the JSON type of text. This will automatically add into our header a Content-Type of `application/json`. \
In the text field, we simply add JSON with the keys and values we want

![JSON request](https://github.com/MYF95/crm-api-agilemonkeys/blob/master/public/postman/posting_json.png)

## Adding an authorization token to our requests
Given we have obtained our authorization token, we simply have to head over the `Authorization` tab and select `Bearer token` in the type dropdown. There, we will add our token to the field on the right, which will make our requests use the token.

![Authorization token image](https://github.com/MYF95/crm-api-agilemonkeys/blob/master/public/postman/authorization_token.png)

## Uploading a file via params
To upload a file for our customers avatars, we need to add inside the body of our request a new `avatar` key.

![Postman upload file](https://github.com/MYF95/crm-api-agilemonkeys/blob/master/public/postman/uploading_image.png)

As we can see in the image, we have to select the body tab and check on `form-data` to be able to add our image. \
We use avatar as a key, since it's the one defined inside our api, and proceed to mark the key as file by selecting `file` when we hover over the key. \
As the last step, we simply upload the image we want and proceed to fill the rest of the params based on the request we want.

## Using another version of the API
Our API has a test v2 set in place, where we can do a GET /customers request given we have an authorization token. To be able to do this request and check it works, we have to add inside the `Headers` tab and add a new key of `Accept` with a value of \
`application/vnd.customers.v#{version}+json`.

![V2 API test](https://github.com/MYF95/crm-api-agilemonkeys/blob/master/public/postman/api_v2.png)