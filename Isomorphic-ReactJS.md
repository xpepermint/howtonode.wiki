# Server Side

Install all the dependencies.

```
npm i --save-dev nodemon
npm i --save babel express react react-router@1.0.0-beta2 ejs
```

Open `package.json` and configure a new executable script that will run the server.

```js
  "scripts": {
    "server": "./node_modules/.bin/nodemon --exec ./node_modules/.bin/babel-node --stage 0 -- index.js",
    ...
  },
```

Create main `./index.js` file and write a simple express app.

```js
import express from 'express';

let app = express();

app.use(express.static(__dirname+'/public'));
app.set('views', __dirname+'/views');
app.set('view engine', 'ejs');

app.get('*', require('./app/server'));

app.listen(4444);
```

Create react middleware `./app/server.js` which will render react on server.

```js
import React from 'react';
import Router from 'react-router';
import Location from 'react-router/lib/Location';

let routes = require('./routes');

export default (req, res) => {
  let location = new Location(req.path, req.query);

  Router.run(routes, location, (error, state, transition) => {
    let html = React.renderToString(<Router {...state}/>);
    res.render('index', { html });
  });
};
```

Create react routes file `./app/routes.js`.

```js
import React from 'react';
import Router, {Route} from 'react-router';

import App from './components/App';
import About from './components/About';
import Locations from './components/Locations';

export default (
  <Route path="/" component={App}>
    <Route path="about" component={About}/>
    <Route path="locations" component={Locations}/>
  </Route>
);
```

Create components that we defined earlier in the routes file.

```js
// ./app/components/App.js
import React from 'react';
import {RouteHandler, Link} from 'react-router';

class App extends React.Component {
  render() {
    return (
      <div>
        <ul>
          <li><Link to="/">Home</Link></li>
          <li><Link to="/about">About</Link></li>
          <li><Link to="/locations">Locations</Link></li>
        </ul>
        {this.props.children}
      </div>
    );
  }
}

export default App;
```

```js
// ./app/components/About.js
import React from 'react';

class About extends React.Component {
  render() {
    return <div>About</div>;
  }
}

export default About;
```

```js
// ./app/components/Locations.js
import React from 'react';

class Locations extends React.Component {
  render() {
    return <div>Locations</div>;
  }
}

export default Locations
```

Create main view file `./views/index.ejs`.

```html
<!doctype html>
<html>
  <head>
    <title>React App</title>
  </head>
  <body>
    <div id="app"><%- html %></div>
  </body>
</html>
```

**IMPORTANT:** It's important to create `./public/favicon.ico` file becuase our app handles all requests as react paths. Browser will always require a favicon.

You can now run the as `npm run server` and navigate to `http://localhost:4444/`.

# Client Side 

Install dependencies.

```
npm install --save-dev webpack webpack-dev-server minimist compression-webpack-plugin hash-webpack-plugin extract-text-webpack-plugin react-hot-loader babel-loader style-loader css-loader stylus-loader 
npm install --save express-hash-webpack
```

Open `./package.json` file and define scripts for running webpack actions.

```
  "scripts": {
    ...
    "webpack:build": "./node_modules/.bin/webpack",
    "webpack:server": "./node_modules/.bin/webpack-dev-server --inline --devtool eval --progress --colors --hot --port 4445 --host 127.0.0.1 --content-base public/assets/",
     ...
  }
```

Create main file `./app/client.js`.

```js
require('./styles/index.styl');

import React from 'react';
import Router from 'react-router';
import BrowserHistory from 'react-router/lib/BrowserHistory';
import routes from './routes';

React.render(<Router history={new BrowserHistory} children={routes}/>, document.getElementById('app'));
```

Create `./app/styles/index.styl` file where we will put stylesheets.

Create webpack configuration file `./webpack.config.js`.

```js
var path = require('path');
var argv = require('minimist')(process.argv.slice(2));
var webpack = require('webpack');
var CompressionPlugin = require('compression-webpack-plugin');
var HashPlugin = require('hash-webpack-plugin');
var ExtractTextPlugin = require('extract-text-webpack-plugin');

var config = {
  entry: {
    bundle: path.resolve(__dirname, 'app/client.js')
  },
  output: {
    path: path.resolve(__dirname, 'public/assets'),
    filename: '[name].[hash].js',
    publicPath: 'http://' + (argv.host || 'localhost') + ':' + (argv.port || 8080) + '/',
  },
  module: {
    loaders: [
      {test: /\.js(x)?$/, loaders: ['react-hot', 'babel'], exclude: /node_modules/},
      {test: /\.js$/, loader: 'babel-loader', exclude: /node_modules/},
      {test: /\.json$/, loaders: ['json']},
      {test: /\.css$/, loader: ExtractTextPlugin.extract('style-loader', 'css-loader')},
      {test: /\.styl$/, loader: ExtractTextPlugin.extract('style-loader', 'css-loader!stylus-loader')},
    ]
  },
  plugins: [
    new webpack.NoErrorsPlugin(),
    new webpack.optimize.UglifyJsPlugin(),
    new webpack.optimize.DedupePlugin(),
    new CompressionPlugin(),
    new HashPlugin({path: path.resolve(__dirname, 'public/assets') }),
    new ExtractTextPlugin('[name].[hash].css')
  ]
};

module.exports = config;
```

Change the `./views/index.ejs` file by adding bundles.

```html
<!doctype html>
<html>
  <head>
    <title>React App</title>
    <link href="<%- assetPath('bundle.css') %>" media="all" rel="stylesheet" type="text/css" />
  </head>
  <body>
    <div id="app"><%- html %></div>
    <script src="<%- assetPath('bundle.js') %>" type="text/javascript" async></script>
  </body>
</html>
```

Open `./index.js` and integrate webpack.

```js
...
import assets from 'express-hash-webpack';
...
app.use(assets({
  hashPath: './public/assets',
  assetTemplate: 'http://localhost:4445[path][name][hash][ext]'
}));
...
```

# Flux

We'll use [alt](http://alt.js.org) package which works well with isomorphic react applications.

```
npm i --save alt fetch
```

We will update `Locations` component which will fetch data from server. Put sample data to `./public/locations.json`. 

```json
[{ "name": "Ljubljana" }, { "name": "Maribor" }]
```

Create main file `./app/alt.js`.

```js
import Alt from 'alt';

let alt = new Alt();

export default alt;
```

Create action class `./app/actions/LocationActions.js`.

```js
import alt from '../alt';

class LocationActions {
  updateLocations(locations) {
    this.dispatch(locations);
  }
}

export default alt.createActions(LocationActions);
```

Create store class `./app/stores/LocationStore.js`.

```js
import alt from '../alt';
import LocationActions from '../actions/LocationActions';

class LocationStore {
  constructor() {
    this.locations = [
      {name: 'Ljubljana'},
      {name: 'Kranj'}
    ];

    this.bindListeners({
      handleUpdateLocations: LocationActions.UPDATE_LOCATIONS
    });
  }

  handleUpdateLocations(locations) {
    this.locations = locations;
  }
}

export default alt.createStore(LocationStore, 'LocationStore');
```

Edit `./app/components/Locations.js`.

```js
import React from 'react';
import LocationStore from '../stores/LocationStore';

class Locations extends React.Component {

  constructor() {
    super();
    this.state = LocationStore.getState();
  }

  componentDidMount() {
    LocationStore.listen(this.onChange);
  }

  componentWillUnmount() {
    LocationStore.unlisten(this.onChange);
  }

  onChange(state) {
    this.setState(state);
  }

  render() {
    return (
      <ul>
        {this.state.locations.map((location) => {
          return (
            <li>{location.name}</li>
          );
        })}
      </ul>
    );
  }
}

export default Locations;
```

# Libraries

* [fetch](https://github.com/github/fetch): Ajax data loader.
* [react-intl](http://formatjs.io/react/): Internationalization