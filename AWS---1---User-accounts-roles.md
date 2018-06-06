## 1. User accounts/roles (IAM)
IAM stands for Identity and Access Management, i.e. all the user stuff.

We each need user accounts, with the appropriate permissions/scopes, for the various AWS services we'll use/require and so that the rest of you can't rob me! 

### Basic definitions 
An _IAM User_ is an individual who can login to the AWS portal and complete certain tasks. This starts with a 'root user' (the account holder). The root user can setup more users. Normally these subsequent users have less access and thus can do less damage. 

_Groups_ consist of IAM user permissions and IAM users that are assigned to groups and thus inherit those permissions.

_Roles_ are really important for using AWS, each role in the system can do a set of tasks (or even one individual task) within the system, working with one 'module' to do certain things. 

### Groups

We first created a group called 'FishNet' and assigned these permissions:

* Full access to Elastic Beanstalk - Permission set: AWSElasticBeanstalkFullAccess  
* Full access to IAM - Permission set: IAMFullAccess

**THIS IS NOT BEST PRACTICE. USERS SHOULD BE GIVEN THE MINIMUM PERMISSIONS REQUIRED TO DO THEIR JOB, BUT AS WE'RE NOT CLEAR YET WHAT PERMISSIONS ARE REQUIRED, BETTER TO MAKE OUR LIVES SIMPLER.**

Login URL: https://333051901029.signin.aws.amazon.com/console
