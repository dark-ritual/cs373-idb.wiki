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
Bootstrap was originally created by Twitter in 2010 and has quickly become one of the most popular open-source frameworks for easily developing responsive, mobile first projects. Bootstrap includes HTML and CSS based design templates as well as optional JavaScript plugins. Along with using Bootstrap's grid system to make our application layout aesthetically pleasing, our application also utilizes Bootstrap for cross-browser, cross-platform, and cross-device compatibility.
<br>
Full documentation, including how to get started with Bootstrap, can be found at <a href="http://getbootstrap.com/">http://getbootstrap.com/</a>
######How we used it:
Bootstrap supplies us with a lot of tools that helped us develope a responsive website that supports multiple devices and window sizes as well as themes that includes buttons, navigation bars, and other awesome tools/asthetics. In our case, it allowed us to quickly build a responsive barebones of our website and let us concentrate on the backend while having a website to test it with.
<br>
Shannel and Tonya were the main contributors to the bootstrap implementation and website design. They learned from Lynda.com (which is an amazing site) most of their skills regarding Bootstrap.
<br><br>

#####<a name="angular">AngularJS</a>
AngularJS is an open-source web application framework maintained by Google. This framework addresses the many challenges encountered when developing single-page applications by providing architectures such as client-side model-view-controller and model-view-viewmodel.
<br>
Full documentation, including how to get started with AngularJS, can be found at <a href="https://angularjs.org/">https://angularjs.org/</a>
<br>
######How we used it:
Our application utilizes AngularJS controllers and document object model to present dynamic content through two-way data-binding and the automatic synchronization of models and views. This will basically populate the tables in the Cards, Sets, and Artists pages with all the information regarding the cards. AngularJS will also be used to create the page for the card once the user clicks on the link in one of the tables. This content will be created on-demand and will show the most recent edition of the card and will allow the exploration of the database via links on the page.

#####<a name="javascript">JavaScript</a>
JavaScript is a high-level, dynamic, untyped, and interpreted programming language. Alongside HTML and CSS, JavaScript is one of the essential tools for creating a website and is supported by all modern browsers.
<br>
Full documentation, including how to get started with JavaScript, can be found at <a href="https://www.javascript.com/">https://www.javascript.com/</a>
<br>
######How we used it:
Our application will utilize custom AngularJS controllers, which are written in JavaScript, to communicate with the API, provide data binding, and provide code reuse capabilities. This is used for the tables and the dynamic loading of content in the individual card's page.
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
<br>
Full documentation, including how to get started with SQLAlchemy, can be found at <a href="http://www.sqlalchemy.org/">http://www.sqlalchemy.org/</a>
<br>
######How we used it:
We use SQLAlchemy to create, manage and modify our MySQL database that contains the relational data for our Cards, Artists, Sets, and Card Editions. Our models are currently organized as:
<br>
![UML Diagram](http://yuml.me/29a74c47)
<br>
This graph shows how we organize the data within the database. As you can see we have the 3 models with their own private key as well as other data, but the Editions model is what connects all of the models. This is because Magic: The Gathering Card Game has multiple editions of the same card, and in order to be able to show all of the card's editions we have to uniquely identify every card edition. We also dont have an "Editions" tab because this would become redundant as the card stay the same but the artist and other low-level importance data would be the only information to change.

#####<a name="flask">Flask</a>
Flask is micro web framework written in Python and based on the Werkzeug WSGI toolkit and Jinja2 template engine.
<br>
Full documentation, including how to get started with Flask, can be found at
<a href="http://flask.pocoo.org/">http://flask.pocoo.org/</a>
<br>
######How we used it:
We use Flask in order to run our webapp in the Carina Clusters and be able to pull data programatically from the Magic: The Gathering RESTful API.

#####<a name="python">Python</a>
Python is a widely used high-level progamming language that is design for code readability and compact code.
<br>
Full documentation, including how to get started with Python, can be found at
<a href="https://www.python.org/">https://www.python.org/</a>
<br>
######How we used it:
Python is the main language our app will be using to scrape data, interact with the MySQL database, respond to API calls, and run tests on the MySQL database and the SQLAlchemy data models.
<br><br>
Scraping data: We will scrape Magic card data using a python script that utilizes the Deckbrew API. Each time it runs, it will use SQLAlchemy to create a fresh copy of the database and populate it with cards, editions, artists, and sets by getting all of the card and set data from Deckbrew. The actual scraping is done using 'get' from the requests module.
<br><br>
Database interaction: We will use the SQLAlchemy extension for Flask to create, populate, and query the database. There will be an SQLAlchemy model for each pillar of content (sets, cards, artists, editions), and the models shall describe how the database tables should be laid out and what relationships exist between them. The search functionality on the website is also implemented via SQLAlchemy and querying the database, rather than using an external search tool or using AngularJS to search the pages on the site.
<br><br>
API calls: We'll use Flask to route specific relative URLs (e.g. '/api/artists/<artist_id>') to use for HTTP requests. The implementation for this relies on the serialization methods within the SQLAlchemy models.
<br><br>
Running tests: We will have python tests that can be run directly from the website, and these tests will make sure that data is correctly inserted into, deleted from, and queried from the database while maintaining database integrity.
