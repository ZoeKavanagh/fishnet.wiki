# User Authentication

## Notes from Authentication

- gem install devise
- bundle install
- rails s
- rails generate devise:install
- go through command prompts in terminal for manual setup
- rails generate devise User (will generate a User model)
- rake db:migrate
- rails s
- (rake routes to check which routes devise has pre-made)
- rails generate devise:views (to customise the views; will create a new devise folder in views)

in views>layouts>application.html.erb BEFORE "<%=yield%>"
```
  <p class="notice"><%=notice %></p>
  <p class="alert"><%=alert %></p>
```

- Methods:
user_signed_in?


```
before_action :authenticate_user!
```
should come after protect_from_forgery in the controller before_action helper
