Now that you have Sketchy installed, let's go ahead and retrieve a sketch!

We will use [Eager Mode](https://github.com/sbehrens/sketchy/wiki/Eager-Mode) to retrieve a sketch.  Eager mode blocks, so we don't need to do anything special with regards to implementing a client for the API. 

### Create a Sketch

[https://127.0.0.1/eager?url=http://google.com&type=sketch](https://127.0.0.1/eager?url=http://google.com&type=sketch)

PhantomJS is called to retrieve a screenshot of google.com.  

### Create a Scrape

[https://127.0.0.1/eager?url=http://google.com&type=scrape](https://127.0.0.1/eager?url=http://google.com&type=scrape)

PhantomJS is called to retrieve a scrape of google.com, which contains all text from the site with html tags and javascript code removed.  

### Create a HTML

[https://127.0.0.1/eager?url=http://google.com&type=html](https://127.0.0.1/eager?url=http://google.com&type=html)

PhantomJS is called to retrieve the rendered html file from the url provided.  

### What now?
Now that you have created some captures, take a look at Sketchy's [Configuration](https://github.com/sbehrens/sketchy/wiki/Configuration) and [API Documentation](https://github.com/sbehrens/sketchy/wiki/API) to leverage all the powerful features of Sketchy! 