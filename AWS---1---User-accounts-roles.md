## 1. User accounts/roles (IAM)
IAM stands for Identity and Access Management, i.e. all the use stuff.

We each need user accounts with the appropriate permissions/scope for the various AWS services we'll use/require and so that the rest of you can't rob me! 

### Basic definitions 
An _IAM User_ is an individual who can login to the AWS portal and complete certain tasks. This starts with a 'root user' (the account holder (Ben for this project)) and that root user can setup more users. Normally these subsequent users have less access and thus can do less damage. 

_Groups_ consist of IAM user permissions and IAM users are signed to groups and thus inherit those permissions.

_Roles_ are really important for using AWS, each role in the system can do a set of tasks (or even one individual task) within the system, working with one 'module' to do certain things. 

### Groups

We first created a group called 'FishNet' and assigned this permissions:

* Full access to Elastic Beanstalk - AWSElasticBeanstalkFullAccess  
* Full access to IAM - IAMFullAccess

**THIS IS NOT BEST PRACTICE. USERS SHOULD BE GIVEN THE MINIMUM PERMISSIONS REQUIRED TO DO THEIR JOB, BUT AS WE'RE NOT CLEAR YET WHAT PERMISSIONS ARE REQUIRED, BETTER TO MAKE OUR LIVES SIMPLER.**

Login URL: https://333051901029.signin.aws.amazon.com/console
