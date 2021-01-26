# Deploy Photo Site on AWS EC2 instance

## Create an EC2 instance

Login AWS management console. Select EC2 service.
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/1.png)

Select **Launch Instance**.
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/2.png)

Choose **Ubuntu Server 20.04 LTS (HVM)**.
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/3.png)

Some Settings
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/4.png)
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/5.png)
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/6.png)
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/7.png)
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/8.png)
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/9.png)
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/10.png)

Successfully create an instance. Launch it.
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/11.png)

## Install Docker

Click on the created instance.
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/12.png)

Connect to the instance.
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/13.png)
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/14.png)
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/15.png)

Following steps are refer to the guide [here](https://docs.docker.com/engine/install/ubuntu/).

Run ```sudo apt-get update```
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/17.png)

Run ```apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common```
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/18.png)

Run ```curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -```
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/19.png)

Run ```sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"```
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/20.png)

Run ```sudo apt-get update```
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/21.png)

Run ```sudo apt-get install docker-ce docker-ce-cli containerd.io```
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/22.png)

## Run Docker Container

Create an .env file containing the necessary environment variables for the Photo Site. See [README.md](https://github.com/SuYehTarn/PhotoSite/blob/main/README.md)
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/23.png)

Run the Docker container with ```sudo docker run -dp 3000:3000 --env-file <env-file-name> ysu19/photo-site```.
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/24.png)

Check if the container is running with ```sudo docker ps```.
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/25.png)

# Photo Site Functionalities

Check the public DNS from the instance status page.
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/26.png)

Using browser to connect with **http** protocol to the **port 3000**. The front page list all user information.
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/27.png)

Click on the user name and access to ```/photo/index/<user-id>```. The page list all photos belong to the user with the specific id. Under Each Photo, list all comments to the photo.
![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/28.png)

# Author

Su, Yeh-Tarn - ysu19@horizon.csueastbay.edu