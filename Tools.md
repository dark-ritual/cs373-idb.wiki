###Tools
<ul>
<li><a href="#front">Front End Tools</a></li>
<li><a href="#back">Back End Tools</a></li>
</ul>
***
<br>

####<a name="front">Front End Tools</a>

The front end of our application was designed with the goal of creating an interactive and dynamic website that provides a consistent user experience across browsers, platforms, and devices. To accomplish this goal, we utilized the following tools in the development of our application.

<ul>
<li><a href="#bootstrap">Bootstrap</a></li>
<li><a href="#angular">AngularJS</a></li>
<li><a href="#javascript">JavaScript</a></li>
</ul>
<br>
#####<a name="bootstrap">Bootstrap</a>
Bootstrap was originally created by Twitter in 2010 and has quickly become one of the most popular open-source frameworks for easily developing responsive, mobile first projects. Bootstrap includes HTML and CSS based design templates as well as optional JavaScript plugins.
<br><br>
Along with using Bootstrap's grid system to make our application layout aesthetically pleasing, our application also utilizes Bootstrap for cross-browser, cross-platform, and cross-device compatibility.
<br><br>
Full documentation, including how to get started with Bootstrap, can be found at <a href="http://getbootstrap.com/">http://getbootstrap.com/</a>
<br><br>
######How we used it:
<br>
Bootstrap supplies us with a lot of tools that helped us develope a responsive website that supports multiple devices and window sizes as well as themes that includes buttons, navigation bars, and other awesome tools/asthetics. In our case, it allowed us to quickly build a responsive barebones of our website and let us concentrate on the backend while having a website to test it with. 
<br>
Shannel and Tonya were the main contributors to the bootstrap implementation and website design. They learned from Lynda.com (which is an amazing site) most of their skills regarding Bootstrap.
<br><br>
#####<a name="angular">AngularJS</a>
AngularJS is an open-source web application framework maintained by Google. This framework addresses the many challenges encountered when developing single-page applications by providing architectures such as client-side model-view-controller and model-view-viewmodel.
<br><br>
Our application will utilize AngularJS controllers and document object model to present dynamic content through two-way data-binding and the automatic synchronization of models and views.
<br><br>
Full documentation, including how to get started with AngularJS, can be found at <a href="https://angularjs.org/">https://angularjs.org/</a>
<br><br>
#####<a name="javascript">JavaScript</a>
JavaScript is a high-level, dynamic, untyped, and interpreted programming language. Alongside HTML and CSS, JavaScript is one of the essential tools for creating a website and is supported by all modern browsers.
<br><br>
Our application will utilize custom AngularJS controllers, which are written in JavaScript, to communicate with the API, provide data binding, and provide code reuse capabilities.
<br><br>
Full documentation, including how to get started with JavaScript, can be found at <a href="https://www.javascript.com/">https://www.javascript.com/</a>

***
<br>
####<a name="back">Back End Tools</a>

<ul>
<li><a href="#sqlalchemy">SQLAlchemy</a></li>
<li><a href="#flask">Flask</a></li>
<li><a href="#python">Python</a></li>
</ul>
<br>
#####<a name="sqlalchemy">SQLAlchemy</a>
SQLAlchemy is a Python SQL toolkit and Object Relational Mapper. This toolkit is essential for Python webapps that require SQL database integreation and management.
<br><br>
We use SQLAlchemy to create, manage and modify our SQL database
 that contains the relational data for our Cards, Artists, Sets, and Card Editions. Our models are currently organized as:
![UML Diagram](http://yuml.me/29a74c47)
 <br><br>
Full documentation, including how to get started with SQLAlchemy, can be found at <a href="http://www.sqlalchemy.org/">http://www.sqlalchemy.org/</a>
<br>
#####<a name="flask">Flask</a>
Flask is micro web framework written in Python and based on the Werkzeug WSGI toolkit and Jinja2 template engine.
<br><br>
We use Flask in order to run our webapp in the Carina Clusters and be able to pull data programatically from the Magic: The Gathering RESTful API.
<br><br>
Full documentation, including how to get started with Flask, can be found at 
<a href="http://flask.pocoo.org/">http://flask.pocoo.org/</a>
<br>
#####<a name="python">Python</a>
Python is a widely used high-level progamming language that is design for code readability and compact code.
<br><br>
Since Python is the main language our app will be using to pull data and populate the database as well as the Cards/Sets/Artits pages, we have also created multiple python programs to test our SQLAlchemy models. These tests will check the integrity of the datbase as well as the functions of each model within the database. 
<br><br>
Full documentation, including how to get started with Python, can be found at        
<a href="https://www.python.org/">https://www.python.org/</a>