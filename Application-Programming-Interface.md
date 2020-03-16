## So, what is an API? ##

![My big question: what is it?](https://media.giphy.com/media/XAZXdtskTiFVIpGpJV/giphy.gif)

API is an acronym for [**Application Programming Interface**](https://en.wikipedia.org/wiki/Application_programming_interface).

APIs act as **interfaces** - they allows applications to communicate with each other.

**Clients** send _requests_ to the API **server** which returns a _response_ after interpreting the request and performing any necessary actions.

APIs act as a layer of **security** - applications do not need to fully expose themselves to each other; they can communicate using these requests and responses.

This means we don't need to expose our database with our data in it directly over the internet!

APIs act as a layer of **abstraction** - clients can treat the underlying system in an abstract way without needing to know any of the implementation details.

Going back to our example - even if we were okay with exposing our database over the internet, the client would need to be able to use the technology our database uses (e.g. database engine and dialect etc) and understand our implementation of it (e.g. schemas and tables etc).

## What do the App Factory Team do with them? ##

In terms of what the [App Factory Team](https://github.com/app-factory-team) commonly do, we are talking about [**Web APIs**](https://en.wikipedia.org/wiki/Web_API) that use the [Hypertext Transfer Protocol (HTTP)](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol).

We have so far used APIs for two main use cases:

* To underpin front end services we produce such as web applications - the client is our own web application that runs in a user's browser
* To expose data to other back end applications - the client is another application that runs on another server

The API we are building today is the first use case - we have a web application front end that we need to provide data to.

## Testing the API using Postman ##

The API we have built here runs a **HTTP server**. It expects to receive HTTP _requests_ and will send HTTP _responses_.

[Postman](https://www.postman.com/) is a **HTTP client** and a popular and common API testing tool - it can send HTTP _requests_ and show us the HTTP _responses_ received.

> **Show the thing!**
>
> - We can use Postman to send HTTP requests to our API.
>
> - We can interact with a database using an API as an interface. 

## Next ##

Now we've seen a bit about _what_ APIs are - _how_ do we start building them?

Before we start building, we need to decide how the API is going to run (technologies) and what we are going to use build it (tools).

[Let's look at the technologies and tools we're going to use to build this](./Tools-and-Technologies)
