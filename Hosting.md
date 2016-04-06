
###Topics
<ul>
<li><a href="#About">About Carina and Docker</a></li>
<li><a href="#Create">Creating a Carina cluster</a></li>
<li><a href="#Connect">Connecting to the Carina cluster</a></li>
<li><a href="#Install">Installing Docker Compose</a></li>
<li><a href="#Deploy">Deploying to the Carina cluster</a></li>
</ul>

###<a name="About">About Carina and Docker</a>
Carina is a Rackspace service that is currently in open beta. Carina is a container runtime environment that offers performance, container-native tools, and portability. It is in certain ways similar to a traditional virtualization environment, but instead of virtualizing a whole system it simply runs processes in a sterile environment without them knowing that they aren't being run in a normal fashion. It is built on the open source Docker-Swarm project. Docker, in essence, utilizes features of the Linux kernel to achieve its light-weight version of virtualization.
<br>
When these two are paired, they offer a dynamic and efficient way of developing websites that perform background calculations and other processes in order to show a dynamic website. In our case we are using Carina as the hosting service that runs our website as well as scraping the data from the DeckBrew database. Docker is the tool we are using to deploy to Carina with some small and efficient bash scripts that perform all the necessary steps for a complete deployment and publishing. 