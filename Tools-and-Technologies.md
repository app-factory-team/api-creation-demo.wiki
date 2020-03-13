## Technologies ##

For this demonstration, we are going to use the language, runtime environment and framework we are most familiar with and use at work.

**Language:** [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

In the [App Factory Team](https://github.com/app-factory-team), our primary language for software is JavaScript - it is simple, flexible and importantly for people like us that make 'full stack' applications, can be used in both the _front end_ (web applications) and _back end_ (server code like APIs), so multiple languages don't need to be learned.

JavaScript was originally created to run in web browsers for web applications - this is the usual runtime environment for JavaScript. We want to use it to create an API though, so we need a runtime environment for running JavaScript on a server.

**Runtime Environment:** [Node.js](https://nodejs.org/en/)

Node.js is a runtime environment for JavaScript. It allows us to run JavaScript code on servers.

This means we can create back end services using JavaScript!

Node.js has some native modules that allow us to use HTTP, but it'd still be pretty inefficient for us to build the entire web server from scratch as we'd be re-inventing the wheel - APIs are a pretty common use case and luckily for us there is a popular framework available that we can use to build our application on.

**Framework:** [Express](http://expressjs.com/)

Express is a framework for creating web applications. It has a set of functions that will allow us to easily run a web server, makes defining the _routes_ of our API very simple and will handle the routing of requests made to our web server for us.

Frameworks like Express also allows us to easily run [_middleware_](http://expressjs.com/en/guide/using-middleware.html) that we can use to separate concerns such as logging, authentication and authorisation from our business logic code - these things will be out of scope for this presentation/demonstration though.

## Tools ##

Now we know what technologies we intend on using, we can select some tooling that will allow us to develop this application.

We need some way of obtaining the Express framework package so we can use it in our application and in future may need to update the version. We need a _package manager_ for this.

We also need some way to version our code, especially as there are multiple developers working on it at once (well, not for this demonstration but usually!), we need to allow multiple people to make changes to the code at the same time. We need _version control_ for this.

To make our lives easier (though of slightly lesser importance), it would also be good if we had some easy way to catch mistakes in invalid syntax early, easily format code so that we maintain consistency between developers such that we don't have changes in format confuse our other changes and an easy way to navigate the files in the application while we are developing. We need a _code editor_ for this.

**Package Manager:** Node Package Manager (NPM)

**Version Control:** Git and GitHub (and GitHub Desktop)

**Code Editor:** Visual Studio Code (VS Code)

## Next ##

[Let's get started building the API](./Starting-to-build-the-application)