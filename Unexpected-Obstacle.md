# Failed to Import Ubuntu ```.ova``` File as AMI
For AWS EC2 instances with Ubuntu 16.04, 18.04, and 20.04 environment, the ```.ova``` file can be successfully exported, but the exported ```.ova``` file cannot be successfully imported as AMIs. The import message is showed as below.

![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/31.png)

Recently, there is a similar [report](https://forums.aws.amazon.com/thread.jspa?messageID=968862#968862).

Review the [OS systems supported](https://docs.aws.amazon.com/vm-import/latest/userguide/vmie_prereqs.html) for importing and exporting from AWS EC2, Ubuntu 18.04 and 16.04 are listed. This may explain the failure of importing ```.ova``` file based on Ubuntu 20.04, but still cannot explain the two other situations.

Using Amazon Linus 2 do not encounter the same problem.