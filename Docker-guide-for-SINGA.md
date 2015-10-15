
#### Build SINGA base image
 
````
# git clone https://github.com/apache/incubator-singa
# cd incubator-singa
# sudo docker built -t singa/base . 
# sudo docker images
REPOSITORY             TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
singa/base             latest              XXXX                XXX                 2.01 GB
````

#### Build SINGA with Mesos and Hadoop
````
# cd incubator-singa/mesos
# sudo docker build -t singa/mesos .
# sudo docker images
REPOSITORY             TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
singa/mesos             latest              XXXX                XXX                 5.01 GB
````

To launch a container, use `docker run` command. For example, to launch a container named `node0` running SINGA:

````
# sudo docker run -dt --name node0 singa/base /usr/bin/supervisord
````