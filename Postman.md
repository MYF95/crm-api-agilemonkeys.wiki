# Using Postman
We are currently using Postman to check and test any requests to our API. \
Here we will add some tips or frequently asked questions regarding how to test certain endpoints.

## Making requests by sending JSON parameter

## Uploading a file via params
To upload a file for our customers avatars, we need to add inside the body of our request a new `avatar`key.

[Postman upload file](https://gyazo.com/900d8082ed1a8ca51c8d0bba6f60727e)

As we can see in the image, we have to select the body tab and check on `form-data` to be able to add our image. \
We use avatar as a key, since it's the one defined inside our api, and proceed to mark the key as file by selecting `file` when we hover over the key. \
As the last step, we simply upload the image we want and proceed to fill the rest of the params based on the request we want.