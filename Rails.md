## The Basics

Run these commands to set up rails with postgresql:

```
$ gem install rails - installs rails using ruby gems
$ gem install pg - installs postgres
$ rails new fishnet --database=postgresql - creates a Rails app configured for Postgresql
$ bundle install - installs the software packages
$ rake db:setup - to run the database
$ rails server (or rails s) - starts the server; check for any errors on the webpage at localhost:3000
```


#### Setting up RSpec Rails:

Run this command to install RSpec Rails:

```
$ gem install rspec-rails
```

Add rspec-rails to the :test and :development groups in the Gemfile:

```
group :test, :development￼ do
  'gem rspec-rails', '~> 3.7.0'
end
```




