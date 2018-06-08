#### What is Factory Bot?

Factory bot is a gem that helps with test fixtures. Fixtures are a testing aid that will create a fixed environment in which tests are run (often referred to as a test context).

Factory_bot specifically helps with very simple syntax so that's easy for us to get going with testing very quickly. 

#### Setting up factory bot

TBC

#### How we think we need to use it

**Creating states for our models in a unified way that are easily referenced:**
```ruby
# spec/support/factories.rb

FactoryBot.define do
  factory :post do
    user 1
    body 'Sandroller horn shark walu. Candlefish mosquitofish morwong spiny eel.'
  end
end
```

**create**
```ruby
before (:each) do
  create(:post)
end
```

This magic works.
