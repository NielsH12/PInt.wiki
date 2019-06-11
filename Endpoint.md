The endpoint keyword is used to define a restful web service at specific URL

When defining an endpoint the following are defined

* A string, serving as the identifier
* A url that calls are forwarded to
* A number of resources exposed by the server


***


```
endpoint SomeWebServer {
    url:"http://myServer.example.org"

    resource myResource {
        path:"resource"
        verb: GET
        produces: json
    }
}
```