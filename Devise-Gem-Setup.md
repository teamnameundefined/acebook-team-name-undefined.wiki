# Step by step process for devise gem and thus setting up users 

## Add Devise Gem

1. Add to gemfile: 

   `gem 'devise'`

2. To ensure that this gem is installed: 

   `bundle install`

## Set up devise in your app

3. Setup devise in app with command: 

   `rails g devise:install`

## Configure Devise

4. Define default URl options in environment files by placing the following line into 'config/environments/development.rb' before the `end`.

   `config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }`

5. Add alert and notice into app for user so they know if their login/signup is successful. This is done buy adding the following code to 'app/views/layouts/application.html.erb' just before `<%= yield %>`
```ruby
   <% if notice %>
     <p class="alert alert-success"><%= notice %></p>
   <% end %>
   <% if alert %>
     <p class="alert alert-danger"><%= alert %></p>
   <% end %>
```
## Setup the User model

6. Use a bundled generator script to create the user model and migrate the user database by using the following commands:

   `rails g devise user`

   `rails db:migrate`

## Add sign-up and login links

7. Create a navigation bar in 'app/views/layouts/application.html.erb'. The following code snippet placed into this erb file will allow the user to tell easily if they have been logged in successfully. 

```ruby

<p class="navbar-text pull-right">
   <% if user_signed_in? %>
     Logged in as <strong><%= current_user.email %></strong>.
     <%= link_to 'Edit profile', edit_user_registration_path, :class => 'navbar-link' %> |
     <%= link_to "Logout", destroy_user_session_path, method: :delete, :class => 'navbar-link'  %>
   <% else %>
     <%= link_to "Sign up", new_user_registration_path, :class => 'navbar-link'  %> |
     <%= link_to "Login", new_user_session_path, :class => 'navbar-link'  %>
   <% end %>
   </p>

```

8. To force the user to login page if they haven't logged in add the following de snippet to 'app/controllers/application_controller.rb' after `protect_from_forgery with: :exception`.

   `before_action :authenticate_user!`

9. To link the user to the posts page after signup or login go to 'config/routes.rb' and add the following code before the `end`.

   `root to: 'posts#index'`

## Create your first user

10. Make sure rails server is running then visit 'http://localhost:3000/users/sign_up' to create the first user.




