#### How it works so far

#### Summary of test coverage


#### Decisions made
1. Using the rails generator command, after some googling, settled on using the multiple rather than the singular, i.e.:
```ruby
rails g controller Posts
```
And NOT:
```ruby
rails g controller Post
```
2. The controller method for '/posts/' is called all.
3. To maintain best practice, we're using html5 elements to display each post. Article (with header), time and main.
