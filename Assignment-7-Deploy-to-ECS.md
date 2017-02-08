## Assignment 7 - Deploy to ECS
### Prerequisites
- Student has Github account
- Student has a DockerHub account
- Student has an AWS account
- Student has Docker installed.
- Adequate bandwidth. This is not a cafe exercise.
- Student has completed Assignment 5

### Concepts Introduced
- EC2 Container Service Deployment

## Step 0 - Fork my repo
```
git clone https://github.com/pdxdiver/ecs-push.git
cd ecs-push
git fork
```

## Step 1 - Create Docker Hub account

* Sign up for Docker Hub account @ https://hub.docker.com
* Create a repository called `django-web`
* Remember your repository name, username and password

## Step 2 - Setup your access keys

* On 'nix OSes edit  `~/.bashrc`
Add or edit the following lines to the file replacing with your AWS credentials"

```
export AWS_ACCESS_KEY=<REPLACE WITH YOURS>
export AWS_SECRET_KEY=<REPLACE WITH YOURS>
```

Save and then run `source ~/.bashrc` to export environment variables to your current shell environment.

## Step 3 - Buid your container and validate that our tests are working

In ./bin/docker-push.sh change 

```docker push pdxdiver/django-web:latest``` to ```docker push `<YOUR DOCKER REPO>/django-web:latest11`


Change `docker-compose.yml` file from:

```yaml
web:
    build: .
    image: pdxdiver/django-web
```
to 

```yaml
web:
    build: .
    image: <YOUR_REPO_NAME>/django-web
```

Get your containers built and running:
```
docker-compose up
```

Then initiate the tests:
```
docker-compose run web python manage.py test
```

## Step 4 - Install the ECS Client

From the project root directory run the ecs-cli config script

```
./bin/config-ecs-cli.sh
```
(remembering to substitute your own keypair that you obtained from or uploaded to EC2: https://us-west-2.console.aws.amazon.com/ec2/v2/home?#KeyPairs)

* Verify that the CLI is working properly:
`ecs-cli --version`

## Step 5 - Stand up your ECS Cluster

From the project root directory run the ecs-cli config script
`./bin/standup-ecs-cluster.sh`

Wait for the script to finish:

* Go to the AWS Console|Compute|EC2 Container Instances and inspect your ECS Cluster
* Go to the AWS Console|Management Tools|Cloudformation and check to see that your stack `assign-7-hacko  ` has been created with a status of `CREATE_COMPLETE`

## Step 6 - Configure  Travis

1. Go to `https://travis.ci.org`

2. Hook up your repo to Travis

3. Click on + next to "My Repositories"
[[images/5.1.png]] 

4. Click on the "gear" icon next to your repository
[[images/5.2.png]] 

5. Configure environment variables
[[images/5.3.png]] 
Create the following environment variables:
`ECS CLUSTER` replacing with `assign7-hacko`

`DOCKER_USERNAME` with your docker hub user name

`DOCKER_PASSWORD` with your docker hub password

`AWS_REGION` with `us-west-2`

`AWS_ACCESS_KEY_ID` with your aws access key id

`AWS_SECRET_ACCESS_KEY` with your aws secret access key

**Note** Make sure that your AWS and Docker Hub credentials are not visible

## Step 7 - Deploy

Edit `ecs-deploy.yml`. replace

```
web:
  image: pdxdiver/django-web
```
with

```
  web:
    image: <YOUR DOCKER HUB REPO NAME>/django-web
```

Check your code in:

```
git add .
git commit -m 'first ecs deploy test'
git push
```
Watch the travis console.  When it completes swap over to your AWS Console|Compute|ECS Cluster 
* Click on the `assign7-hacko` cluster
* Click on the `assign7` service
* Click on the `assign7:1` task definition
* Click on the `web` container
* Click on the `external link` address and you should see your DRF API up and running

## Step 8 Destroy your cluster
`ecs-cli down --force`
