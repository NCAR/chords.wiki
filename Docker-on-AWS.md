#### Quick and Dirty
Use EC2 to create a bare-bones Linux, using their standard suggested Linux AMI.

ssh into the image, then:

````
sudo -i
yum update -y
yum install -y docker
service start docker
curl -L https://github.com/docker/compose/releases/download/1.8.0/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
chmod a+x /usr/local/bin/docker-compose
curl -L https://github.com/NCAR/chords_portal/raw/docker/docker-compose.yml > docker-compose.yml
/usr/local/bin/docker-compose pull
/usr/local/bin/docker-compose up -d
docker ps -a
docker volume ls
````

#### CloudFormation
We have a CloudFormation template now, in _bin/docker.template_. It is much simpler than the 
original template. Be sure to specify an ssh key, and to set rollback to false. The create timeout
is a more comfortable 10m.

With this stack running, you can update CHORDS on the AWS instance by:

````
ssh -i <key> <instance ip>
sudo -i
/usr/local/bin/docker-compose -p chords down
/usr/local/bin/docker-compose pull 
/usr/local/bin/docker-compose -p chords up
````

We will come up with some hooks for backing up the database from the mysql volume.

#### Debugging CloudFormation
* Select the standard AWS ssh key.
 When creating the stack, specify a reasonably short creation timeout on the configuration screen.
* Turn off "rollback on failure". If creation fails. the instance will be left running. You will be able to ssh
  and look at logs, try running the commands by hand, etc.
* It's very helpful to look at _/var/log/cfn-init-cmd.log_. There you can examine the creation commands (and output)
  that were derived from the template.

#### Links
* A very detailed [tutorial](http://www.ybrikman.com/writing/2015/11/11/running-docker-aws-ground-up/) about running docker on AWS. It touches on several AWS services, including EC2, ECS and ELB.
