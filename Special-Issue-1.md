This section is about exporting a running EC2 instance. Since the previous sections run Photo Site on an EC2 instance with Ubuntu 20.04 environment, here is supposed to use the same environment. However, after a lot of trial and error, exported ```.ova``` files from Ubuntu 20.04, Ubuntu 18.04, and Ubuntu 16.04 environments cannot import as an AMI with AWS CLI command ```import-image```(See more details in Unexpected Obstacle section). Thus, here use **Amazon Linux 2 AMI (HVM)** instance type for special issue 1.

![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/29.png)


## Set S3 Bucket

Create a bucket named ```photo-site-image```. Set ACL for the bucket. Create a sub-directory ```vms``` in the bucket.

## Export EC2 Instance

About exporting Ec2 instance, see this [guide](https://docs.aws.amazon.com/vm-import/latest/userguide/vmexport.html). The following paragraphs are an overview of the whole procedure. We run following commands on an EC2 instance of **Amazon Linux 2** since it already installed AWS CLI. Alternatively, [install AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2-linux.html) in other environment.

Run following AWS CLI command and set the ```aws_access_key_id```, ```aws_secret_access_key```, and ```region```.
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
aws ec2 create-instance-export-task --instance-id <instance-id> --target-environment vmware --export-to-s3-task file:///home/ec2-user/file.json
```

Checking the progress during exporting.

```
aws ec2 describe-export-tasks --export-task-ids <export-task-id>
```

After the exportation, rename the exported ```.ova``` file in the s3 bucket as ```export-i-ec2.ova``` for convenience.

## Import Image

Create file ```trust-policy.json```
```
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Effect": "Allow",
			"Principal": { "Service": "vmie.amazonaws.com" },
			"Action": "sts:AssumeRole",
			"Condition": {
				"StringEquals": {
					"sts:Externalid": "vmimport"
				}
			}
		}
	]
}
```

Create file ```role-policy.json```.

```
{
	"Version": "2012-10-17",
	"Statement": [
		{	
			"Sid": "FirstStatement",
			"Effect": "Allow",
			"Action": [
				"s3:GetBucketLocation",
				"s3:GetObject",
				"s3:ListBucket"
			],
			"Resource": [
				"arn:aws:s3:::ysu19-image",
				"arn:aws:s3:::ysu19-image/*"
			]
		},
		{
      		"Sid": "SecondStatement",
			"Effect": "Allow",
			"Action": [
				"ec2:ModifySnapshotAttribute",
				"ec2:CopySnapshot",
				"ec2:RegisterImage",
				"ec2:Describe*"
			],
			"Resource": "*"
		}
	]
}
```

Create file ```containers.json```.
```
[
  {
    "Description": "Photo Site OVA",
    "Format": "ova",
    "UserBucket": {
        "S3Bucket": "photo-site-image",
        "S3Key": "vms/export-i-ec2.ova"
    }
}]
```

Run these commands sequentially to create role for import image.
```
aws iam create-role --role-name vmimport --assume-role-policy-document "file:///home/ec2-user/trust-policy.json"

aws iam put-role-policy --role-name vmimport --policy-name vmimport --policy-document "file:///home/ec2-user/role-policy.json"

aws ec2 import-image --description "Photo Site VM" --disk-containers "file:///home/ec2-user/containers.json"
```

Go to AWS Console, select EC2 service. 

![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/30.png)

Select the imported AMI, launch as an EC2 instance.

## Reinstate Photo Site

Start Docker with following command.
```
sudo systemctl start docker
```

Run Docker container according to the steps in [Intro and Purpose](https://github.com/SuYehTarn/PhotoSite/wiki/Intro-and-Purpose) section.

## Reference

* [Exporting an instance as a VM using VM Import/Export](https://docs.aws.amazon.com/vm-import/latest/userguide/vmexport.html#vmexport-prerequisites)