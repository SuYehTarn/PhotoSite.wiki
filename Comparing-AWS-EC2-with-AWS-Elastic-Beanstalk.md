## AWS Elastic Beanstalk

Elastic Beanstalk is a combination of several AWS services under a single management, it automatically includes the following AWS resources:


* An Amazon Elastic Compute Cloud (Amazon EC2) instance (virtual machine)
* An Amazon EC2 security group
* An Amazon Simple Storage Service (Amazon S3) bucket
* Amazon CloudWatch alarms
* An AWS CloudFormation stack
* A domain name


Additionally, it automatically manage the issues of capacity provisioning, load balancing, scaling, and application health monitoring for the deployed web application. Benefiting from the automatic management, the user can release from the composition and management of web application, and focus on the design of web application. However, only the usage of AWS resource, such as EC2 instance or S3 bucket, would be in the charge.

## Comparison

As an AWS EC2 only provides the computing core for a web application, AWS Elastic Beanstalk is more than AWS EC2. Considering the price, it would be the same. Considering the management, if we expect the scale of the web application will continue to grow, and we do not want to put effort in management, Elastic Beanstalk would be a better choice.

## Reference

[What is AWS Elastic Beanstalk?](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html)

## Author

Su, Yeh-Tarn - ysu19@horizon.csueastbay.edu