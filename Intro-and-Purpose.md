# Photo Site

Photo Site is a project of a Ruby on Rails web application demonstration. Photo Site presents would have following functionalities.

1. Listing all users in a table on the front page.
2. Presenting the photo-related data for each photo.

![](https://github.com/SuYehTarn/PhotoSite/blob/main/wiki_img/33.png)

In order to implement these functionalities, The basic skill of MVC framework is applied. User, Photo, and Comment models and related migrations are created. Controller and related routes for these two main functionalities are created. Some helpers for these functionalities are created. 

## Prepare Docker Image

### Install Docker

In order to create docker image, install Docker in the developing environment. See [here](https://docs.docker.com/get-docker/).

### Compose Docker File

Create a file named ```Dockerfile``` under the root direction of the web application project. The file discribes the executing environment of the web application as follows.

```
FROM ruby:2.7.2-alpine
RUN apk update && apk add build-base ruby-full yarn nodejs sqlite-dev
RUN mkdir /app
WORKDIR /app
COPY Gemfile /app/Gemfile
COPY Gemfile.lock /app/Gemfile.lock
RUN bundle install
ENV RAILS_ENV production
COPY . .
CMD rake db:migrate RAILS_ENV=production assets:precompile && rails server
```

* Using image [ruby:2.7.2-alpine](https://hub.docker.com/_/ruby) from Docker Hub. It provide basic environment for executing ruby based on Alpine Linux system.
* Install related packages with ```apk```.
* Make the root direction ```/app``` and change the working direction.
* Copy the Gemfiles of the web application and install the dependencies with ```bundle install```.
* Set the server to production mode.
* Copy the main content of the application.
* Prepare the database and assets and start the server.

### Build Docker Image

Build the Docker image under the root direction of the web application project with following command.

```docker build -t <docker-hub-user-id>/photo-site .```

### Push Docker Image

Login Docker Hub with the following command.

```docker login```

Create a repository with the same name of this Docker image on the Docker Hub. See [here](https://docs.docker.com/docker-hub/repos/).

Push the Docker image to the Docker Hub under the root direction of the web application project with the following command.

```docker push <docker-hub-user-id>/photo-site```

## AWS Related

### Create Amazon S3 Bucket

Login Amazon account and create a S3 bucket. Upload the images to the bucket and place in to direction ```/assets/images```.

### Create Amazon EC2 Instance

Login Amazon account and create an EC2 instance of Ubuntu Server 20.04 LTS (HVM). See [video](https://youtu.be/mBp1UT99j3s). Refer to [Amazon EC2 documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html).

## Create Docker Container

### Install Docker

In order to create docker container, install Docker on the EC2 instance. Sequentially run the following instructions.
```
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```
For more details, see [here](https://docs.docker.com/get-docker/).

### Set Environment Variables

Create environment file ```aws.env``` under the working direction of EC2 instance.

```
AWS_BUCKET_NAME=<aws-bucker-name>
AWS_REGION=<aws-region>
AWS_ACCESS_KEY_ID=<aws-access-key-id>
AWS_SECRET_ACCESS_KEY=<aws-secret-access-key>
```

The following step pass those environment variables with docker CLI.

### Run Docker Image

Create and run the docker image with following image.

```sudo docker run -dp 3000:3000 --env-file aws.env <docker-hub-user-id>/photo-site```

Eventually, the Photo Site is accessible the public IPv4 DNS of the EC2 instance at port 3000.

## Tutorial Video

[Overall Tutorial](https://youtu.be/etcQ0B7AFXU). More videos are provided in the [Tutorial Videos](https://github.com/SuYehTarn/PhotoSite/wiki/Tutorial-Videos) section.


## Author

Su, Yeh-Tarn - ysu19@horizon.csueastbay.edu