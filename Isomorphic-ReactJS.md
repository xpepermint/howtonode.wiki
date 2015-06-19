# Server Side

Install all the dependencies.

```
npm i -g nodemon babel
npm i --save express react react-router@1.0.0-beta2 ejs
```

Open `package.json` and configure a new executable script that will run the server.

```js
  "scripts": {
    "server": "nodemon --exec babel-node --stage 0 -- index.js",
    ...
  },
```

Create main `./index.js` file and write a simple express app.

```js
import express from 'express';

var app = express();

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
    var html = React.renderToString(<Router {...state}/>);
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
import Features from './components/Features';

export default (
  <Route path="/" component={App}>
    <Route path="about" component={About}/>
    <Route path="features" component={Features}/>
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
          <li><Link to="/features">Features</Link></li>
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
// ./app/components/Features.js
import React from 'react';

class Features extends React.Component {
  render() {
    return <div>Features</div>;
  }
}

export default Features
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
npm install -g webpack
npm install --save 
```

Create main file `./app/client.js`.

```js
import React from 'react';
import Router from 'react-router';
import BrowserHistory from 'react-router/lib/BrowserHistory';
import routes from './routes';

React.render(<Router history={new BrowserHistory} children={routes}/>, document.getElementById('app'));
```

Configure `webpack`.