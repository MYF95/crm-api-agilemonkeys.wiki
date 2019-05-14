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
end
config.navigational_formats = []
```
Since we are using the login and logout endpoints, we define where we dispatch the token to. \
We also took the opportunity to define an expiration_time of 30 mins. \
The last line removes flash messages functionality from Devise, which we won't use since we are in API only mode.

After adding the basic configuration, we will create a new model using the blacklist revocation strategy. To do so, we first have to generate a new migration:

```
#20190513155823_create_jwt_blacklist.rb
class CreateJwtBlacklist < ActiveRecord::Migration[5.2]
  def change
    create_table :jwt_blacklist do |t|
      t.string :jti, null: false
      t.datetime :exp, null: false
    end
    add_index :jwt_blacklist, :jti
  end
end
```
And create a new file with the name jwt_blacklist.rb as the model for this strategy:
```
# /app/models/jwt_blacklist.rb
class JWTBlacklist < ApplicationRecord
  include Devise::JWT::RevocationStrategies::Blacklist
  self.table_name = 'jwt_blacklist'
end
```
Lastly, we configure our User model generated with devise to add the strategy:
```
# /app/models/user.rb
class User < ApplicationRecord
  devise :database_authenticatable, :registerable, :recoverable, 
         :rememberable, :validatable, 
         :jwt_authenticatable, jwt_revocation_strategy: JWTBlacklist
end
```

### Using the token from Devise-JWT
[Github issue regarding the usage of Devise-JWT token](https://github.com/waiting-for-dev/devise-jwt/issues/76
)

With the previous configuration set in place, we can call to `request.env['warden-jwt_auth.token']` to get the authorization token and use it as authorization.

## TODO - Additional configuration that was done in the project

## Cors
Inside the `cors.rb` file, we just uncomment the block of code regarding activating Cors, and change the origins to '*', since in this case we don't care about where the origin is from (including localhost).

```
Rails.application.config.middleware.insert_before 0, Rack::Cors do
  allow do
    origins '*'
    resource '*',
      headers: :any,
      methods: [:get, :post, :put, :patch, :delete, :options, :head]
  end
end
```