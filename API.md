##API Authentication##
Authentication can be setup to use token auth.  This is located in the `config-default.py` file:
    
    # Token Auth Setup
    REQUIRE_AUTH = False
    AUTH_TOKEN = 'your_token_here_and_what_not'

If `REQUIRE_AUTH` is set to True, all requests to Sketchy will require the token specified.  You must send the token with the following header for each request:

    Token: your_token_here_and_what_not

Here is an example with Token auth:

    POST /api/v1.0/capture HTTP/1.1
    Host: 127.0.0.1:5000
    Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
    Accept-Language: en-US,en;q=0.5
    Accept-Encoding: gzip, deflate
    Content-Type: application/json
    Token: this_is_my_super_secret_token
    Connection: keep-alive
    Content-Length: 32
    
    {"url": "https://google.com"}

    
###API Calls###
To use the API, you must set your content-type to application/json.

```
Content-Type: application/json
```

**API Calls**

| HTTP Method | URI | ACTION | 
| ----------- | --- | ------ |
| GET | http://[hostname]/api/v1.0/capture | Retrieve a list of captures |
| GET | http://[hostname]/api/v1.0/capture/[id] | Retrieve a specific capture | 
| POST | http://[hostname]/api/v1.0/capture | Create a new capture |

**Create a new capture only**

***POST Request***

    {
        "url": "https://google.com"
    }

***POST Response***

    HTTP/1.0 201 CREATED
    Content-Type: application/json
    Content-Length: 266
    Server: Werkzeug/0.9.4 Python/2.7.5
    Date: Wed, 14 May 2014 16:03:33 GMT

    {
        "job_status": "CREATED", 
        "capture_status": null,
        "created_at": "2014-05-14 09:03:33.497800", 
        "html_url": null, 
        "id": 1, 
        "modified_at": "None", 
        "scrape_url": null, 
        "sketch_url": null, 
        "url": "https://google.com", 
        "url_response_code": null
    }


**Check URL status code only**

***POST Request***

    {
        "url": "https://google.com",
        "status_only": true
    }

***POST Response***

    HTTP/1.0 201 CREATED
    Content-Type: application/json
    Content-Length: 266
    Server: Werkzeug/0.9.4 Python/2.7.5
    Date: Wed, 14 May 2014 16:03:33 GMT

    {
        "job_status": "CREATED", 
        "capture_status": null,
        "created_at": "2014-05-14 09:03:33.497800", 
        "html_url": null, 
        "id": 1, 
        "modified_at": "None", 
        "scrape_url": null, 
        "sketch_url": null, 
        "url": "https://google.com", 
        "url_response_code": null
    }

**Create capture and specify a callback*

***POST Request***

    {
        "url": "https://google.com",
        "callback": "https://scumblr.mysite.com/callback"
    }

***POST Response***

    HTTP/1.0 201 CREATED
    Content-Type: application/json
    Content-Length: 288
    Server: Werkzeug/0.9.4 Python/2.7.5
    Date: Wed, 14 May 2014 16:03:33 GMT

    {
        "job_status": "CREATED", 
        "callback": "https://scumblr.mysite.com/callback",
        "capture_status": null,
        "created_at": "2014-05-14 09:03:33.497800", 
        "html_url": null, 
        "id": 1, 
        "modified_at": "None", 
        "scrape_url": null, 
        "sketch_url": null, 
        "url": "https://google.com", 
        "url_response_code": null
    }