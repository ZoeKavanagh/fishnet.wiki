### Install the command line interface

[IGNORE THESE OFFICIAL STEPS](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install.html)

**Summary steps**

1. Install command line package
2. Get credentials from AWS
3. Login
4. Get SSL certificate for server
5. Connect to server

#### 1. Install command line package

```
brew install awsebcli
```

#### 2. Get credentials from AWS

1. [Login into the AWS portal](https://333051901029.signin.aws.amazon.com/console)
2. Go to the IAM dashboard.
3. Select the 'Rotate your access keys' dropdown and click 'Manage User Access Keys'.
4. Go to 'Security credentials' tab, and click the 'Create access key' button.
5. Download the CSV and keep safe - you won't be able to access the secret bit again otherwise.

#### 3. Login to _Elastic Beanstalk_ (eb) for the first time

```
eb init
(Select the London region) 16
Enter ACCESS KEY
Enter SECRET KEY
(Select fishnet-prod) 1
```
#### 4. Get SSL certificate for server

I've provided an ssh key (a certificate for secure access).  We need to put it in the right folder.

Check that your .ssh folder exists
```
cd ~
ls -a
```

If folder is not there, create a directory for .ssh

```
mkdir .ssh
```

Assuming the file is in the downloads folder:
```
cd ~
mv Downloads/portfolioEC2Instance.pem .ssh/portfolioEC2Instance.pem
```
**AGAIN, THIS ISN'T BEST PRACTICE - WE SHOULD EACH HAVE OUR OWN .PEM FILE**

#### 5. Connect to the server terminal

The following should now just work:

```
eb ssh
```