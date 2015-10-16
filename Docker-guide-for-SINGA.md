This guide explains how to set up a development environment for SINGA. A cluster environment can be launched over one or multiple physical nodes. 

1. [Build SINGA base](#build_base)
2. [Build SINGA with Mesos and Hadoop](#build_mesos)
3. [Launch stand-alone SINGA](#launch_stand_alone)
4. [Launch pseudo-distributed SINGA on one node](#launch_pseudo)
5. [Launch distributed SINGA on multiple nodes](#launch_distributed)

---

<a name="build_base"></a>
#### Build SINGA base image
 
````
# git clone https://github.com/apache/incubator-singa
# cd incubator-singa/docker
# sudo docker built -t singa/base . 
# sudo docker images
REPOSITORY             TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
singa/base             latest              XXXX                XXX                 2.01 GB

````

The result is the image containing a built version of SINGA. 

   ![singa/base](http://www.comp.nus.edu.sg/~dinhtta/files/images_base.png)
*singa/base Docker image, containing library dependencies and SINGA built from source.*

--

<a name="build_mesos"></a>
#### Build SINGA with Mesos and Hadoop
````
# cd incubator-singa/docker/mesos
# sudo docker build -t singa/mesos .
# sudo docker images
REPOSITORY             TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
singa/mesos             latest              XXXX                XXX                 5.01 GB
````
   ![singa/mesos](http://www.comp.nus.edu.sg/~dinhtta/files/images_mesos.png)
   *singa/mesos Docker image, containing Hadoop and Mesos built on top of SINGA*

--

<a name="launch_stand_alone"></a>
#### Launch stand-alone SINGA
To launch a container, use `docker run` command. For example, to launch a container named `node0` running SINGA:

````
# sudo docker run -dt --name node0 singa/base /usr/bin/supervisord
````