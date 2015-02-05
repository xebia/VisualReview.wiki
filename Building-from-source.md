In order to create the executable jar you need to have [Leiningen](https://github.com/technomancy/leiningen), the de facto standard build tool for Clojure projects.

The server has a dependency on the viewer, which is a [Grunt](http://gruntjs.com/) project. For this, you will need to have [Node.js](http://nodejs.org/download/) installed.

The project root is marked with [project.clj](https://github.com/xebia/VisualReview/blob/master/project.clj). From anywhere inside of the project, run:

```bash
lein uberjar
```

This will create the visualreview-standalone.jar in the `target` folder