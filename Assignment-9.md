## Assignment 9 - Deploy a Service to Elastic Container Service (ECS)

### Prerequisites
- Student has Docker installed locally
- Student has Github account
- Student has an AWS account
- Student has completed Assignment 8

### Assignment Outline

![](https://github.com/hackoregon/hacku-devops-2017/blob/master/images/assign9.png)

### Concepts Introduced
- Infrastructure as Code
- CloudFormation 
- Elastic Container Service
- Auto Scaling Groups

## Goals
- Stand up a CloudFormation stack
- Build a Docker container image via Travis
- Deploy that container image to CloudFormation

### Step 0 - Bootstrap your ECS environment

* Pull the [repo](https://github.com/pdxdiver/ecs-refarch-cloudformation) in assignment 8 and follow the steps in [Assignment 8](https://github.com/hackoregon/hacku-devops-2017/wiki/Assignment-8)
 
### Step 1 - Fork the repo

* https://github.com/pdxdiver/assignment9

### Step 2 - Setup your local environment variables

In `env.sh` make sure the environment variables match your service scenario.

* DOCKER_REPO - Your Docker Repository (Change)
* DOCKER_IMAGE - Your Docker Image (Keep it the same for this exercise)
* DEPLOY_TARGET - Valid Values (LOCAL, INTEGRATION, PRODUCTION). Leave it as LOCAL.

### Step 3 - Local configuration files 

* Ensure you've got the  `project_config.py` file

### Step 4 - Select the correct docker-compose template

* **localdb-docker-compose.yml** if you have a local db to test with
* **remotedb-docker-compose.yml** if you have will be testing with a remote db

### Step 5 - Build your docker project

* Inspect `build-proj.sh` - understand what it does
* Execute `build-proj.sh`
 
### Step 6 - Start your docker project

* Inspect `start-proj.sh` - understand what it does
* Execute `start-proj.sh`
* Ensure  your swagger interfaces defintions comes up [http://localhost:8000/homeless](http://localhost:8000/homeless)

### Step 7 - Test your docker project

* Inspect `test-proj.sh` - understand what it does
* Execute `test-proj.sh`

### Step 8 - Test your docker project

* Inspect `.travis.yml` - understand what it and the reference shell scripts actually do
* Execute `test-proj.sh` (??? we think Dan meant something else)

### Step 9 - Hook up your repo and configure [travis-ci.org](travis-ci.org)

* Enable the assignment9 repo in Travis and add the following ENVIRONMENT variables:
- AWS_ACCESS_KEY_ID - Your AWS Credentials (for accessing the ECS cluster)
- AWS_SECRET_ACCESS_KEY - Your AWS Credentials (for accessing the ECS cluster)
- AWS_DEFAULT_REGION - where Travis will find your ECS cluster.  Use **us-west-2**
- CONFIG_BUCKET - Where we keep the db connection secrets.  Use **assign9-config**
- DOCKER_REPO - Your docker repo
- DOCKER_IMAGE - The service name image.  Use **homeless-service**
- DOCKER_USERNAME - your username (not your email address) for docker.com
- DOCKER_PASSWORD - your password for docker.com
- DEPLOY_TARGET - What environment are we deploying to.  Use **integration**
- PROJ_SETTINGS_DIR - Where we keep the downloaded configuration secrets.  Use **homelessAPI**
- ECS_SERVICE_NAME - Get it from your ECS Cluster
- ECS_CLUSTER_NAME - Get it from your ECS Cluster

### Step 10 - Push some code and watch it build and deploy

* Make a trivial change and watch Travis build and deploy

### Step 11 - confirm your deployment went as planned

* find your ALB URL and browse to see if the /homeless/ endpoint is responding
* look in ECS Container Service > cluster > homeless-service > task - which container image is your cluster using for the homeless-service task?

### Step 12 - Cleanup

* ** IMPORTANT** Tear down your ECS cluster, by deleting the master stack


