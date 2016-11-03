## Building

Building Sabaki requires [Node.js 6.2.x or later](https://nodejs.org/en/download/) and npm. First, clone Sabaki:

~~~
$ git clone https://github.com/yishn/Sabaki
$ cd Sabaki
~~~

### Desktop version

Install the dependencies of Sabaki using npm:

~~~
$ npm install
~~~

You can build Sabaki by using one of the three build instructions depending on the target OS:

* `$ npm run build:win` for Windows
* `$ npm run build:linux` for Linux
* `$ npm run build:osx` for macOS

The binaries will be created in `Sabaki/bin/`.

### Web version

Checkout the `web` branch and install the dependencies for the web version:

```
$ git checkout web
$ npm install
```

To build Sabaki, use one of the following build instructions:

* `$ npm run build:dev` uses [browserify](https://github.com/substack/node-browserify/) to create a human readable build
* `$ npm run build:web` creates a minified version

This creates a `build.js` file in the `Sabaki/browser` directory. To run Sabaki, simply open `Sabaki/browser/index.html` in a modern web browser, preferably Chrome.

## Tests

To run the (currently very limited) unit tests, use:

~~~
$ npm test
~~~
