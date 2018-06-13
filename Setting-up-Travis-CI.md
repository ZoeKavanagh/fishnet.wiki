#### Sign-in to GitHub with Travis and connect your repo

Visit https://travis-ci.org/ and sign in with your GitHub login.  Travis will show all of the repos in your git, you just need to select the repo that you would like to activate Travis for (Fishnet for us).

#### Create your .travis.yml file

Within your application, you will need to add a file 
```
touch .travis.yml
```
This will tell Travis what it needs to do in order to setup your application.  The commands we included in our yml file were:

```
language: ruby

rvm:
  - 2.5.1

script:
  - bundle
  - bin/rails db:drop
  - bin/rails db:create
  - bin/rails db:migrate
  - bundle exec rspec spec
  - bin/rails server
```

#### Run your build
Travis will run as soon as you commit your last changes to your repo.