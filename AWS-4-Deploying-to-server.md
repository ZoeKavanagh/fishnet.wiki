This should be a very simple process with _Elastic Beanstalk_ as we've currently set it up.  Follow the steps on the previous page and then go to your local Git repo.  Every time you commit, you can deploy the latest version of your repo to the server with the following:

```
eb deploy

```

If this works successfully, EC2 will print to the terminal the various steps its completing until it stops. 