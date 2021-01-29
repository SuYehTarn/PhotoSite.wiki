This section is about exporting a running EC2 instance. Since the previous sections run Photo Site on an EC2 instance with Ubuntu 20.04 environment, here is supposed to use the same environment. However, after a lot of trial and error, exported ```.ova``` files from Ubuntu 20.04, Ubuntu 18.04, and Ubuntu 16.04 environments cannot import as an AMI with AWS CLI command ```import-image```(See more details in Unexpected Obstacle section). Thus, here use **Amazon Linux 2 AMI (HVM)** instance type for special issue 1.
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/29.png)

Suppose we are running a Docker container of Photo Site on Amazon Linux 2 instance. 

# Export EC2 Instance

About exporting Ec2 instance, see this [guide](https://docs.aws.amazon.com/vm-import/latest/userguide/vmexport.html). The following paragraphs is an overview of the whole procedure.

## Set S3 Bucket

Create a bucket named ```photo-site-image```. Set ACL for the bucket. Create a sub-directory ```vms``` in the bucket.

## Exporting

Run following [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2-linux.html) command and set the ```aws_access_key_id```, ```aws_secret_access_key```, and ```region```.
```
aws configure
```
The ```region``` variable must matched the belonging region of the AWS S3 bucket.

Create ```file.json``` with following contents.
```
{
    "ContainerFormat": "ova",
    "DiskImageFormat": "VMDK",
    "S3Bucket": "photo-site-image",
    "S3Prefix": "vms/"
}
```

Run following command to export the specified instance as ```.ova``` file to the S3 bucket ```photo-site-image```.
```
aws ec2 create-instance-export-task --instance-id <instance-id> --target-environment vmware --export-to-s3-task file://~./file.json
```