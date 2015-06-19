Install dependencies.

```
npm i -g babel nodemon
npm i --save express react react-router ejs
```

Open `package.json` and define a new executable script.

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

app.get('*', require('./components/server'));

app.listen(4444);
```

Create react server rendering middleware `./components/server.js`.

```js
import React from 'react';
import Router from 'react-router';

let routes = require('./routes');

export default function(req, res, next) {

  Router.run(routes, req.path, function (Handler, state) {

    let html = React.renderToString(<Handler/>);
    res.render('index', { html });

  });
};
```

Create main view file `./views/index.ejs`.

```html
<!doctype html>
<html>
  <head>
    <title>React Isomorphic Server Side Rendering Example</title>
  </head>
  <body>
    <div id="react-main-mount">
      <%- html %>
    </div>
  </body>
</html>
```

Create app routes file `./components/routes.js`.

```js
import React from 'react';
import Router, {Route} from 'react-router';

import App from './App';
import About from './About';
import Features from './Features';

export default (
  <Route handler={App}>
    <Route name="about" handler={About}/>
    <Route name="features" handler={Features}/>
  </Route>
);
```

Define app components.

```js
// App.js
import React from 'react';
import {RouteHandler} from 'react-router';

class App extends React.Component {
  render() {
    return (
      <div>
        App
        <RouteHandler/>
      </div>
    );
  }
}

export default App;
```

```js
// ./components/About.js
import React from 'react';

class About extends React.Component {
  render() {
    return <div>About</div>;
  }
}

export default About;
```

```js
// ./components/Features.js
import React from 'react';

class Features extends React.Component {
  render() {
    return <div>Features</div>;
  }
}

export default Features
```

You can now run the as `npm run server` and navigate to `http://localhost:4444/`.