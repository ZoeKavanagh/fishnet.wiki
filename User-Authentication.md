# User Authentication

## Commands for Setting up Devise

- `gem install devise`
- `bundle install`
- `rails s`
- `rails generate devise:install`
- go through command prompts displayed in the terminal for manual setup
    - paste this in **config/environments/development.rb** file:

      `config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }`
      - replace the "host" and "port" with production URL
    
    - in **views/layouts/application.html.erb BEFORE "<%=yield%>"**, paste the following codes:

        `<p class="notice"><%=notice %></p>`

        `<p class="alert"><%=alert %></p>`

    - `rails generate devise:views` (Run this to customise the views. This will create a new devise folder in views)

- `rails generate devise User` (will generate a User model)
- `rails db:migrate`
- `rails s` (might be a good idea to check rake routes to see which routes devise has pre-made)




- Methods:
user_signed_in?


```
before_action :authenticate_user!
```
should come after protect_from_forgery in the controller before_action helper
