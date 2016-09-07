#### Debugging CloudFormation
* Select the standard AWS ssh key.
 When creating the stack, specify a reasonably short creation timeout on the configuration screen.
* Turn off "rollback on failure". If creation fails. the instance will be left running. You will be able to ssh
  and look at logs, try running the commands by hand, etc.
* It's very helpful to look at _/var/log/cfn-init-cmd.log_. There you can examine the creation commands (and output)
  that were derived from the template.

http://www.ybrikman.com/writing/2015/11/11/running-docker-aws-ground-up/

````
sudo -i
yum update -y
yum install -y docker
service start docker
curl -L https://github.com/docker/compose/releases/download/1.8.0/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
chmod a+x /usr/local/bin/docker-compose
cat > docker-compose.yml
/usr/local/bin/docker-compose pull
/usr/local/bin/docker-compose up -d
docker ps -a
docker volume ls
````