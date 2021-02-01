# Elastic IP Address for AWS EC2 Instance

According to the special issue 1 section, an EC2 instance would be exported to a S3 buckets as an ```.ova``` file, and then the ```.ova``` file would be imported as AMI, eventually the AMI would be launched as a new EC2 instance and the whole reinstate process is finally completed. However, the new instance will have a different IP address from the original instance, means it will not be able to access from the original IP address. To persist the accessibility of the web application, we can utilize the Elastic IP address.

The Elastic IP address is an AWS service providing static IPv4 address for AWS EC2 instance. The service is accessible in the web console of AWS EC2 service. User can allocate static IPv4 address for their EC2 instance. User can associate the original Elastic IP address with the new instance after reinstating their EC2 instance. This would be a convenient way of keep the web application accessible with the same URL regardless of the changing of the EC2 instance based on. See [here](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html) for more details.

In some situations, using a Elastic IP address cost some fees. Allocating an elastic IP and associating with a running EC2 instance is free in some restrictions. However, in order to facilitate the utility of Elastic IP address, the service charge for about 0.005USD/hour if an Elastic IP address is not associated with a running EC2 instance. See [here](https://aws.amazon.com/ec2/pricing/on-demand/) for more details.

# Author

Su, Yeh-Tarn - ysu19@horizon.csueastbay.edu
