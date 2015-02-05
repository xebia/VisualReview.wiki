In order to create the executable jar you need to have [Leiningen](https://github.com/technomancy/leiningen), the de facto standard build tool for Clojure projects.

The server also contains GUI code for internet browsers, which is set up as a typical Javascript project in the /viewer directory. For this, you will need to have [Node.js](http://nodejs.org/download/), [Grunt](http://gruntjs.com/) and [Bower](http://bower.io/) installed.

The project root is marked with [project.clj](https://github.com/xebia/VisualReview/blob/master/project.clj). From anywhere inside of the project, run:

```bash
lein uberjar
```

This will create the visualreview-standalone.jar in the `target` folder