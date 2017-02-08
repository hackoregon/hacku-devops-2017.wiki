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

* Delete current repo if you have it already 

```
git clone https://github.com/pdxdiver/ecs-push.git
cd ecs-push
git fork
```

## Step 1 - Create Docker Hub account

* Sign up for Docker Hub account @ https://hub.docker.com
* Create a repository called `django-web`
* Remember your repository name, username and password

## Step 3 - Setup your environment files

* Create secrets environment variables script  `mv secrets.template.sh secrets.sh` - Change to your credentials
* Create environment variables script `mv env.template.sh env.sh` - change:
`DOCKER_REPO` to your docker repo
`DOCKER_USERNAME to your docker username
`AWS_KEY_PAIR` to your AWS Keypair

* From the project root directory run the `secrets.sh` environment config script
```
./bin/config-ecs-cli.sh
```

* From the project root directory run the ecs-cli config script
```
./bin/config-ecs-cli.sh
```

* Verify that the CLI is working properly:
`ecs-cli --version`

* Get your containers built and running:
```
docker-compose up
```

* Then initiate the tests:
```
docker-compose run web python manage.py test
```

* Verify that the CLI is working properly:
`ecs-cli --version`

## Step 4 - Stand up your ECS Cluster

* From the project root directory run the ecs-cli config script
`./bin/standup-ecs-cluster.sh`

Wait for the script to finish:

* Go to the AWS Console|Compute|EC2 Container Instances and inspect your ECS Cluster
* Go to the AWS Console|Management Tools|Cloudformation and check to see that your stack `assign-7-hacko  ` has been created with a status of `CREATE_COMPLETE`

## Step 5 - Configure  Travis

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

`AWS_ACCESS_KEY_ID` with your aws access key id

`AWS_SECRET_ACCESS_KEY` with your aws secret access key

**Note** Make sure that your AWS and Docker Hub credentials are not visible

## Step 7 - Deploy

Check your code in:

```
git add .
git commit -m 'some random ecs deploy test'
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
