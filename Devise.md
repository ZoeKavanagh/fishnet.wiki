### Devise Setup

- Add the following line to the Gemfile: `gem 'devise'`
- Run `bundle install`
- Run `rails generate devise:install`
- Go through the command prompts displayed in the terminal for manual setup
    - paste this in **config/environments/development.rb** file:

      `config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }`
      - **If for Production: replace the "host" and "port" with production URL**
    
    - in **views/layouts/application.html.erb BEFORE "<%=yield%>"**, paste the following codes:

        `<p class="notice"><%=notice %></p>`

        `<p class="alert"><%=alert %></p>`

    - Define where the root route of your application will be. For example, if you will make a welcome_page_controller with an action method of welcome, you would write:
        `root 'welcome_page#welcome'`

    - `rails generate devise:views` (Run this to customise the views. This will create a new devise folder in **/views**)

- `rails generate devise User` (Or substitute 'User' for the name of the model you want. Running this will make a model file called **user.rb** and inserts 'devise_for :users' in routes.rb. This one line sets up all the default routes for User model.)
- Then run `rails db:migrate`

## Adding Sign Up / Login etc
```
<body>
    <p class="notice"><%= notice %></p>
    <p class="alert"><%= alert %></p>

    <% if current_user %>
      <%= link_to "Logout", destroy_user_session_path, method: :delete %>
    <% else %>
      <%= link_to "Register", new_user_registration_path %>
      <%= link_to "Login", new_user_session_path %>
    <% end %>
    <%= yield %>
  </body>
```



