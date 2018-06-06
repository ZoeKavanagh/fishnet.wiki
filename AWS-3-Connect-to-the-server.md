### Install the command line interface

[Official guide](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install.html) - IGNORE THAT HELPFUL

#### Just run...

```
brew install awsebcli
```

### Login/add credentials

#### Get your credentials

1. [Login into the AWS portal](https://333051901029.signin.aws.amazon.com/console)
2. Go to the IAM dashboard.
3. Select the 'Rotate your access keys' dropdown and click 'Manage User Access Keys'.
4. Go to 'Security credentials' tab, and click the 'Creat access key' button.
**5. Download the CSV and keep safe - you won't be able to access the secret bit otherwise.**

#### Login to eb for the first time

```
eb init
(Select the London region) 16
ACCESS KEY
SECRET KEY
(Select fishnet) 1
```

Then add the ssh key I've provided into the right folder, assuming the file is in the downloads folder:
```
mv Downloads/portfolioEC2Instance.pem .ssh/portfolioEC2Instance.pem
```
**AGAIN, THIS ISN'T BEST PRACTICE - WE SHOULD EACH HAVE OUR OWN .PEM FILE**

Connect to the server terminal:
```
eb ssh
```