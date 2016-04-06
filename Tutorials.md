###Tutorials
Here we will show how we built the website from the ground up. Think of it as a tutorial as to how to create your own website just like ours!
<ul>
<li><a href="#front">Carina/Docker Setup</a></li>
<li><a href="#back">Pages with Bootstrap</a></li>
<li><a href="#back">Database and SQL</a></li>
<li><a href="#back">Dynamic Pages with AngularJS</a></li>
<li><a href="#back">Self-building Card Pages</a></li>
<li><a href="#back">Creating a RESTful api</a></li>
</ul>
***
<br>
####<a name="Create">Creating a Carina cluster</a>
1) Sign up for Carina https://app.getcarina.com/app/signup

2) Log in

3) On the Clusters page, click Add Cluster.

4) On the Create Cluster page, enter a name for the cluster (Example: `mycluster`)

5) Wait for cluster to reach **Active** status


####<a name="Connect">Connecting to the Carina cluster</a>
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

####<a name="Install"> Installing Docker Compose</a>
1) Mac and Windows users simply must install [Docker Toolbox](https://www.docker.com/products/docker-toolbox)

2) For Linux, install your OS's [Docker Engine](https://docs.docker.com/engine/installation/)

3) Go to the [Docker Compose repo](https://github.com/docker/compose/releases) and perform the `curl` and `chmod` commands

4) If you receive a "Permission denied" error, try running `sudo -i` first, and then `exit` after the two commands

5) Test the installation with `docker-compose --version`

####<a name="Deploy">Deploying to the Carina cluster</a>

1) Go to the directory that contains the application files.

2) Run the script deploy.sh in terminal.

3) If you are deploying to a newly created cluster, then deploy.sh will successfully deploy the application.

4) If you are not deploying to a newly created cluster, then there may be errors when trying to deploy.

5) If you receive ANY errors when deploying, then first `docker ps -a` and remove any files that have the cluster or application name with `docker rm -f $(process name or ID)`. Then, `docker images` and `docker rmi -f $process name or ID` to remove any images that were associated with the application.

6) Now, your cluster should be clean and ready to re-deploy.
