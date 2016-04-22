###Tutorials
Here we will show how we built the website from the ground up. Think of it as a tutorial as to how to create your own website just like ours!
<ul>
<li><a href="#carina">Carina/Docker Setup</a></li>
<li><a href="#bootstrap">Pages with Bootstrap</a></li>
<li><a href="#sql">Database and SQL</a></li>
<li><a href="#angularjs">Dynamic Pages with AngularJS</a></li>
<li><a href="#card">Self-building Card Pages</a></li>
<li><a href="#restful">Creating a RESTful api</a></li>
</ul>
***
<br>
####<a name="carina">Carina/Docker Setup</a>
#####Creating a Carina cluster
1) Sign up for Carina https://app.getcarina.com/app/signup

2) Log in

3) On the Clusters page, click Add Cluster.

4) On the Create Cluster page, enter a name for the cluster (Example: `mycluster`)

5) Wait for cluster to reach **Active** status

#####Connecting to the Carina cluster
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

#####<a name="Install"> Installing Docker Compose</a>
1) Mac and Windows users simply must install [Docker Toolbox](https://www.docker.com/products/docker-toolbox)

2) For Linux, install your OS's [Docker Engine](https://docs.docker.com/engine/installation/)

3) Go to the [Docker Compose repo](https://github.com/docker/compose/releases) and perform the `curl` and `chmod` commands

4) If you receive a "Permission denied" error, try running `sudo -i` first, and then `exit` after the two commands

5) Test the installation with `docker-compose --version`

#####<a name="Deploy">Deploying to the Carina cluster</a>

1) Go to the directory that contains the application files.

2) Run the script deploy.sh in terminal.

3) If you are deploying to a newly created cluster, then deploy.sh will successfully deploy the application.

4) If you are not deploying to a newly created cluster, then there may be errors when trying to deploy.

5) If you receive ANY errors when deploying, then first `docker ps -a` and remove any files that have the cluster or application name with `docker rm -f $(process name or ID)`. Then, `docker images` and `docker rmi -f $process name or ID` to remove any images that were associated with the application.

6) Now, your cluster should be clean and ready to re-deploy.
<br>
####<a name="bootstrap">Pages with Bootstrap</a>
Bootstrap is a modular HMTL, JS, and CSS framwork created by Twitter and works great for setting up a quick project page or designing the framework of a website. It is pretty easy to setup and amazing to work with once you get the hang of it. To apply Bootstrap themes and tools to your website you need to have either the CDN snippet on your page or the bootstrap css files stored within the site. The two are described below:

#####CDN
For the CDN you simply add the minified Bootstrap CSS and JS, and the optional theming provided by Bootstrap at the header section of your page. 
```
<!-- Latest compiled and minified CSS -->
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css" integrity="sha384-1q8mTJOASx8j1Au+a5WDVnPi2lkFfwwEAa8hDDdjZlpLegxhjVME1fgjWPGmkzs7" crossorigin="anonymous">

<!-- Optional theme -->
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap-theme.min.css" integrity="sha384-fLW2N01lMqjakBkx3l/M9EahuwpSfeNvV63J5ezn3uZzapT0u7EYsXMjQV+0En5r" crossorigin="anonymous">

<!-- Latest compiled and minified JavaScript -->
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/js/bootstrap.min.js" integrity="sha384-0mSbJDEHialfmuBBQP6A4Qrprq5OVfW37PRR3j5ELqxss1yVqOtnepnHVP9aJ7xS" crossorigin="anonymous"></script>
```
These use the MaxCDN address which is recommended, you can use Google's, Microsoft's, or any other CND address you wish but keep in mind that they might not have the same version or get updated as quickly as the MaxCDN.
<br>
Here is an example:
```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <!-- The above 3 meta tags *must* come first in the head; any other head content must come *after* these tags -->
    <title>Bootstrap 101 Template</title>

    <!-- Bootstrap -->
    <link href="css/bootstrap.min.css" rel="stylesheet">

    <!-- HTML5 shim and Respond.js for IE8 support of HTML5 elements and media queries -->
    <!-- WARNING: Respond.js doesn't work if you view the page via file:// -->
    <!--[if lt IE 9]>
      <script src="https://oss.maxcdn.com/html5shiv/3.7.2/html5shiv.min.js"></script>
      <script src="https://oss.maxcdn.com/respond/1.4.2/respond.min.js"></script>
    <![endif]-->
  </head>
  <body>
    <h1>Hello, world!</h1>

    <!-- jQuery (necessary for Bootstrap's JavaScript plugins) -->
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
    <!-- Include all compiled plugins (below), or include individual files as needed -->
    <script src="js/bootstrap.min.js"></script>
  </body>
</html>
```
The <a href="http://getbootstrap.com/getting-started/">Official Bootstrap Website</a> has a ton of useful themes, examples and other resources to get started with your own website. 

#####Local Bootstrap
In order to have a local Bootstrap CSS you will have to download the latest CSS from <a href="http://getbootstrap.com/getting-started/#download">here</a> and add it to your site's directory and link to it as follows:
```
<!DOCTYPE html>
<html lang="en-US">

<head>
    <!-- Bootstrap Stylesheet -->
    <link rel="stylesheet" href="../static/css/bootstrap.min.css">
    ...
</head>
<body>
    ...
    <!-- jQuery (necessary for Bootstrap's JavaScript plugins) -->
    <script src="../static/js/jquery.min.js"></script>
    <!-- Include all compiled plugins (below), or include individual files as needed -->
    <script src="../static/js/bootstrap.min.js"></script>
</body>
```
This should integrate the Bootstrap theming into your website and you are good to go!
<br>
####<a name="sql">Database and SQL</a>
The database and SQL section in this project was the most time consuming section of the project. Most of our time we spent it figuring out how MySQL worked with Carina and how to test them locally as well as on Travis. First thing is setting up the local environment. Since we all use Ubuntu in our team we ended up having the same set-up which helped a lot during testing and I recommend your team does the same to prevent bugs from old and incompatable version. 
#####Setting up MySQL
You will need to download MySQL server and client by opening terminal and running the following:
        $sudo apt-get install mysql-server
        ...
        $sudo apy-get install mysql-client
        ...
These two commands will require you to set up a password for the root user in the databases. 
<br>
####<a name="angularjs">Dynamic Pages with AngularJS</a>
Our website has only one static page, which is the template in which the navigation is contained. Then we used AngularJS to load the templates for the other webpages such as Cards or a Set Instance. We had to setup a controller and other JavaScript stuff that shanell should know. So if you want to know call her and ask her. She will know.
<br>
####<a name="card">Self-building Card Pages</a>
The Card, Set, and Artist instances are dynamically build when you click on one of the names. This eliminates the need to create over 1,600 unique pages for every card, artist and set. We used AngularJS for this as well. So tough luck with that sucka!
<br>
####<a name="restful">Creating a RESTful API</a>
Our website also serves as a RESTful API for other websites that wish to use the MTG database for their own apps. We built the API functionality in the file `carina/app/app.py`, in the section marked `# Routes for JSON API Endpoints`. These functions describe the inner workings of which URL endings produce API responses and how. The decorator on each provides the URL interception functionality, along with which URL patterns should be intercepted. If the URL ends in a variable, it is passed in by name to the function. Flask libraries enable us to write python code that execute mysql statements under (i.e. `Card.query.all()` the hood and turn query results into JSON output (i.e. `json.dumps(cards)`). We use different serialization methods depending on whether we want just a row or a row with its inner relationship reference.

It is wise to lay out the design of your API ahead of time. www.apiary.io is a useful website for this, and can be integrated with github. It has a browser based text editor that behaves in many ways like a desktop text editor, and will start with a very good example layout. Further tutorials and examples about API design and documentation are very easy to find on the web.