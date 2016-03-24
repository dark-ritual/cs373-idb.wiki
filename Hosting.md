#Carina and Docker
Carina is a Rackspace service that is currently in open beta. Carina is a container runtime environment that offers performance, container-native tools, and portability. It is in certain ways similar to a traditional virtualization environment, but instead of virtualizing a whole system it simply runs processes in a sterile environment without them knowing that they aren't being run in a normal fashion. It is built on the open source Docker-Swarm project. Docker, in essence, utilizes features of the Linux kernel to achieve its light-weight version of virtualization.

## Creating a Carina cluster
1) Sign up for Carina https://app.getcarina.com/app/signup

2) Log in

3) On the Clusters page, click Add Cluster.

4) On the Create Cluster page, enter a name for the cluster (Example: `mycluster`)

5) Wait for cluster to reach **Active** status


## Connecting to the Carina cluster
1) On the Carina Control Panel, click the Get Access button associated with your cluster and click **Download File**

2) Save the zip file to a location on your computer (Example: `.../Downloads/`)

3) Unzip the file to `Downloads/mycluster`

4) Download the Docker 1.10.1 client into the unzipped directory ([Linux](https://get.docker.com/builds/Linux/x86_64/docker-1.10.1), [Mac](https://get.docker.com/builds/Darwin/x86_64/docker-1.10.1), [Windows](https://get.docker.com/builds/Windows/x86_64/docker-1.10.1.exe))

5) Open terminal or powershell

6) Configure the client

**Linux/OSX**

        $ cd Downloads/mycluster
        $ mkdir -p $HOME/bin
        $ mv docker-1.10.1 $HOME/bin/docker
        $ chmod u+x $HOME/bin/docker
        $ export PATH=$HOME/bin:$PATH
        $ if [ -f ~/.bash_profile ]; then echo 'export PATH=$HOME/bin:$PATH' >> $HOME/.bash_profile; fi
        $ source docker.env
**Windows**

        $ cd Downloads\mycluster
        $ mkdir "$env:USERPROFILE\bin"
        $ mv docker-1.10.1.exe "$env:USERPROFILE\bin\docker.exe"
        $ $env:PATH += ";$env:USERPROFILE\bin"
        $ [Environment]::SetEnvironmentVariable("PATH", $env:PATH, "User")
        $ Set-ExecutionPolicy -Scope CurrentUser Unrestricted
        $ .\docker.ps1
7) Connect to your cluster and display information about it with `$ docker info` (Linux) or `$ docker.exe info` (Windows)

## Installing Docker Compose
1) Mac and Windows users simply must install [Docker Toolbox](https://www.docker.com/products/docker-toolbox)

2) For Linux, install your OS's [Docker Engine](https://docs.docker.com/engine/installation/)

3) Go to the [Docker Compose repo](https://github.com/docker/compose/releases) and perform the `curl` and `chmod` commands

4) If you receive a "Permission denied" error, try running `sudo -i` first, and then `exit` after the two commands

5) Test the installation with `docker-compose --version`

## Deploying to the Carina cluster
...
