### Devise Setup
The full documentation can be found at https://github.com/plataformatec/devise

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

### Adding Registration and Login Capabilities
Add the below code to **app/views/layouts/application.html.erb**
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
If you would like to see the corresponding Controller Action for the above methods,
(such as destroy_user_session_path) type `rake routes` into your terminal.

If you would also like to add fields for entering first and last name, see below: 

Add below code to **app/views/devise/registrations/new.html.erb** and **/edit.html.erb**
```
<div class="field">
  <%= f.label :firstname %><br />
  <%= f.text_field :firstname  %>
</div>

<div class="field">
  <%= f.label :lastname %><br />
  <%= f.text_field :lastname  %>
</div>
```

To allow these new fields to be added to the database, add the following to **db/migrations/add_devise_to_...** file:
```
##Custom fields
t.string :firstname
t.string :lastname
```

At this stage, if we run the app and sign up, we get the below error in the terminal:
**Unpermitted parameters: :firstname, :lastname**

To resolve this, add the following to **app/controllers/application_controller.rb**:
```
class ApplicationController < ActionController::Base
  # protect_from_forgery with: :expection

  before_action :configure_permitted_parameters, if: :devise_controller?

  def configure_permitted_parameters
    devise_parameter_sanitizer.permit(:sign_up, keys: [:firstname, :lastname])
    devise_parameter_sanitizer.permit(:account_update, keys: [:firstname, :lastname])
  end
end
```
Note the line **protect_from_forgery with: :expection**. This line was included in the Acebook template but prevents the app from running. We will look into this further next week, but it has been commented out for now.




