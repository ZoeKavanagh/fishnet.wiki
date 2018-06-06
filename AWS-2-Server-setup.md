## 2. Server for live (master branch)
While we could use an _instance_ of EC2, which is AWS's virtual container service (cloud). It would be more useful to use _Elastic Beanstalk_ which will include an instance of EC2 but also a database and other useful AWS services we probably don't want/need to think about (e.g. load balancing).

We created an application in _Elastic Beanstalk_ with the name of fishnet-prod. We then created an environment called fishnet-env, selected Ruby as the platform and uploaded the current version of the repo from github. When we clicked the build button it did the following...:

1. Setup a storage bucket (S3 (cloud storage reference)),
2. Created a security group (firewall),
3. Created an EIP (Elastic IP Address),
4. Added an EC2 instance,
5. Attempts to run the repo within the environment.

We set up a database by going to the configuration tab within the fishnet-prod application and selected database at the bottom of the page.  We then created a postgres database.

As this is the database we want to use, we edited our config/database.yml file with the correct environment variable references [found here](https://makersstudents.slack.com/archives/DA60LJ570/p1528289636000206). 