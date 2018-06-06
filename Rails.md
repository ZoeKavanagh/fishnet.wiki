#### The Basics

Run these commands to set up rails with Postgresql:

```
$ gem install rails - installs rails using ruby gems
$ gem install pg - installs postgres
$ rails new fishnet --database=postgresql - creates a Rails app configured for Postgresql
```

Change into your fishnet directory and run the following:
```
$ bundle install - installs the software packages
$ rake db:setup - to run the database
$ rails server (or rails s) - starts the server; check for any errors on the webpage at localhost:3000
```


#### Setting up RSpec Rails:

Run this command to install RSpec Rails:

```
$ gem install rspec-rails
```

Open your text editor and in your Gemfile add rspec-rails to the :test and :development groups section:

```
group :test, :development￼ do
  'gem rspec-rails', '~> 3.7.0'
end
```

Then run these commands to create and migrate the database for the test environment

```
$ rails generate rspec:install
$ bin/rails db:create
$ bin/rails db:migrate
```




