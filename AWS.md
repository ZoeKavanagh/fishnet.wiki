### Steps
1. IAM
2. Setup server
3. Connect to server
4. Deploy


## 2. Server for live (master branch)
While we could use an _instance_ of EC2, which is AWS's virtual (cloud) servers service. It looks like it would be more useful to use _Elastic Beanstalk_ which will include an instance of EC2 but also a database and other useful AWS services we probably don't want/need to think about (e.g. load balancing).

We gave it an application name of fishnet, selected Ruby as the platform and uploaded the current version from github. When we clicked build button it did the following...:

1. Setup a storage bucket (S3),
2. Created a security group,
3. Created an EIP (Elastic IP Address),
4. Added an EC2 instance.


SETUP THE ENV VARIABLES and DB

## To follow...