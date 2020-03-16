## Technologies ##

For this demonstration, we are going to use the language, runtime environment and framework we are most familiar with and use at work.

**Language:** [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

In the [App Factory Team](https://github.com/app-factory-team), our primary language for software is JavaScript - it is simple, flexible and importantly for people like us that make 'full [stack](https://en.wikipedia.org/wiki/Solution_stack)' applications, can be used in both the _front end_ (web applications) and _back end_ (server code like APIs), so multiple languages don't need to be learned.

JavaScript was originally created to run in web browsers for web applications - this is the usual runtime environment for JavaScript. We want to use it to create an API though, so we need a runtime environment for running JavaScript on a server.

**Runtime Environment:** [Node.js](https://nodejs.org/en/)

Node.js is a runtime environment for JavaScript. It allows us to run JavaScript code on servers.

This means we can create back end services using JavaScript!

Node.js has some native modules that allow us to use HTTP, but it'd still be pretty inefficient for us to build the entire web server from scratch as we'd be re-inventing the wheel - APIs are a pretty common use case and luckily for us there is a popular framework available that we can use to build our application on.

**Framework:** [Express](http://expressjs.com/)

Express is a framework for creating web applications. It has a set of functions that will allow us to easily run a web server, makes defining the _routes_ of our API very simple and will handle the routing of requests made to our web server for us.

Frameworks like Express also allows us to easily run [_middleware_](http://expressjs.com/en/guide/using-middleware.html) that we can use to separate concerns such as logging, authentication and authorisation from our business logic code - these things will be out of scope for this presentation/demonstration though.

## Tools ##

![Do something cool](https://media.giphy.com/media/l0G18BkChcRRctMZ2/giphy.gif)

Now we know what technologies we intend on using, we can select some tooling that will allow us to develop this application.

We need some way of obtaining the Express framework package so we can use it in our application and in future may need to update the version. We need a _package manager_ for this.

We also need some way to version our code, especially as there are multiple developers working on it at once (well, not for this demonstration but usually!), we need to allow multiple people to make changes to the code at the same time. We need _version control_ for this.

To make our lives easier (though of slightly lesser importance), it would also be good if we had some easy way to catch mistakes in invalid syntax early, easily format code so that we maintain consistency between developers such that we don't have changes in format confuse our other changes and an easy way to navigate the files in the application while we are developing. We need a _code editor_ for this.

**Package Manager:** [NPM (originally Node Package Manager)](https://www.npmjs.com/)

We will use `npm` to manage the packages, such as Express mentioned above, that our application requires as _dependencies_. Using this, we can pull packages from the `npm` registry and use them as _modules_ in our application.

`npm` also provides us with a few other functions such as being able to define `scripts` that let us run commonly repeated functions, and add additional configuration for the development environment of our application.

**Version Control:** [Git](https://git-scm.com/) and [GitHub](https://github.com/) (and [GitHub Desktop](https://desktop.github.com/))

We use the Git version control system in the team, so will use that.

We will use GitHub to store the code remotely. This is available publicly, so is ideal for this type of thing!

[I](https://github.com/BenBarrett89) personally use a Git client (though other team members may not), mostly for staging files and authoring commits as it provides a more visual interface than the terminal console. I currently use GitHub Desktop for this.

Discussing version control is out of scope for this presentation though.
 
**Code Editor:** [Visual Studio Code](https://code.visualstudio.com/)

A [source code editor](https://en.wikipedia.org/wiki/Source-code_editor) is useful to have for JavaScript development - it provides syntax highlighting, can do static analysis of the code for syntax errors and formatting and allows us to navigate the files easily, have multiple files open etc.

We do not use [Integrated Development Environments (IDEs)](https://en.wikipedia.org/wiki/Integrated_development_environment) due to the nature of JavaScript - it is an [interpreted language](https://en.wikipedia.org/wiki/Interpreted_language), whereas it is typically [compiled languages](https://en.wikipedia.org/wiki/Compiled_language) that benefit from the use of IDEs, though the concepts of what make up an IDE are not well defined.

[I](https://github.com/BenBarrett89) personally use Visual Studio Code, though other team members may not.

## Next ##

Now we have our technologies selected and our tooling ready, we can start to build the API!

[Let's get started building the API](./Starting-to-build-the-application)