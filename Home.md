![Sketchy](http://i.imgur.com/WvGJ8Ri.jpg)
# Overview
Sketchy is a task based API for taking screenshots and scraping text from websites.  Sketchy utilizes PhantomJS with [lazy-rendering](https://github.com/kimmobrunfeldt/url-to-image) to ensure Ajax heavy sites are captured correctly.  Sketchy leverages [Celery](http://www.celeryproject.org/) task management system to allow users to scale Sketchy accordingly and manage time intensive captures.  

Screenshots (sketches), text scrapes, and html files can either be stored locally or on an S3 bucket.  Optionally, token auth can be configured for creating and retrieving captures.  

Sketchy can also perform callbacks if required.  

A [Capture](https://github.com/sbehrens/sketchy/wiki/Models) model contains all of the information associated with taking screenshots, scraping text, and storing html files from a provided URL.  
