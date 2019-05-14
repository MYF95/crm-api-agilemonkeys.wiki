# Development Handbook
In this page we will add small articles regarding issues we faced during the development of the project. \
Workarounds, small tips that are overlooked in some of the [guides provided](https://github.com/MYF95/crm-api-agilemonkeys/wiki/Guide-Resources) will be added here.

## Using DotEnv
[Dotenv github page](https://github.com/bkeepers/dotenv)

To add an environment variable for our project, we just have to:
1. Add the `dotenv-rails` gem into our `:development, :test` group.
2. Create a new file in the root path as `.env`.
3. Add the variable we want: `SECRET_KEY=string`

In this case, we can generate a secret_key using `rake secrets` and adding that into the `.env` file.

## Configuration and steps done to use Devise-JWT
[Devise-JWT github page](https://github.com/waiting-for-dev/devise-jwt) \

Before setting up Devise-JWT, we first need Devise setup in the project. More information regarding this can be found in their [README](https://github.com/plataformatec/devise) \

After having the initial configuration setup for Devise, we can start setting up Devise-JWT. \
We start with some configuration inside `devise.rb`, adding JWT configuration with our Secret key

```
# /config/initializers/devise.rb
config.jwt do |jwt|
  jwt.secret = ENV['DEVISE_JWT_SECRET_KEY']
  jwt.dispatch_requests = [
    ['POST', %r{^/login$}]
  ]
  jwt.revocation_requests = [
    ['DELETE', %r{^/logout$}]
  ]
  jwt.expiration_time = 30.minutes.to_i
```

jwt_blacklist.rb name file is important.

### Using the token from Devise-JWT
[Github issue regarding the usage of Devise-JWT token](https://github.com/waiting-for-dev/devise-jwt/issues/76
)

TODO - Write steps and config needed to use it

## TODO - Additional configuration that was done in the project

## Cors
TODO - Look material used for cors, and why it's needed.