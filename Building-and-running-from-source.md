# Building and running from source
VisualReview server is comprised of two components: a back-end server API and a HTML/CSS/Javascript front-end. The back-end is implemented in the Clojure language using [Leiningen](https://github.com/technomancy/leiningen) for building and dependency management. The front-end uses [AngularJS](https://angularjs.org) with [Grunt](http://www.gruntjs.com) as a build tool and both [NPM](https://nodejs.org/) and [Bower](http://bower.io) for dependency management. Although both these components use different tool chains, the entire project is packaged using a Leiningen task.

## Front-end
Run ```npm install``` and ```bower install``` to install dependencies. Then use ```grunt server``` to run a local server for development on port 9000. This server will only serve the front-end assets (html, css, images, javascript). Any calls to /api will be proxied to localhost:7000, which should be the actual VisualReview server. See below how to start that. 

Front-end tests are created using [Karma](http://karma-runner.github.io) and [Jasmine](http://jasmine.github.io/). To run the tests: ```grunt test```

## Back-end
In order to run the server or to create an executable jar you'll need install [Leiningen](https://github.com/technomancy/leiningen), [JDK 7 or higher](http://www.oracle.com/technetwork/java/javase/downloads/index.html) and tools required for the front-end (see above). After installing these, you can run the following commands:
* run the server: ```lein run```
* generate an executable jar: ```lein uberjar```
* run back-end tests: ```lein test```
* run back-end and front-end tests: ```lein test-all```

To start the server from a clojure REPL, run the ```(com.xebia.visualreview.core/-main)``` form.

For development I highly recommend using [IntelliJ IDE](https://www.jetbrains.com/idea/) combined with the [Cursive plugin](https://cursiveclojure.com/).
