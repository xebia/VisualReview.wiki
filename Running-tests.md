## Server

The unit tests are located in `src/test/clojure`.

The integration tests are located in `src/integration/clojure`.

To run them both, use:
```
lein midje
```
from anywhere within the project.

#### Unit tests
To run only the unit tests, run:
```
lein unit
```
from anywhere within the project. It will run only the tests inside of `src/test/clojure` (using [Midje](https://github.com/marick/Midje))

#### Integration tests
The integration tests will use H2 with a temporary test file as a database. The test server will run on port 8001 (this is not configurable yet). To run the integration tests, use:
```
lein integration
```
from anywhere within the project.

### Viewer

TODO