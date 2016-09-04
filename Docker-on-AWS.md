http://www.ybrikman.com/writing/2015/11/11/running-docker-aws-ground-up/

````
sudo -i
yum update -y
yum install -y docker
curl -L https://github.com/docker/compose/releases/download/1.8.0/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
cat > docker-compose.yml
/usr/local/bin/docker-compose pull
/usr/local/bin/docker-compose up -d
docker ps -a
docker volume ls
````