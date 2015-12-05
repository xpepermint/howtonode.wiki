1. Install the required packages.

```
npm install --save-dev babel-cli
npm install --save-dev babel-core
npm install --save-dev babel-polyfill
npm install --save-dev babel-preset-es2015
npm install --save-dev nodemon
```

2. Open `./packages.json` file and add the properties below.

```
"babel": {
  "presets": ["es2015","stage-0"]
},
"scripts": {
  "clear": "rm -Rf dist",
  "prebuild": "mkdir -p dist",
  "build": "babel src/index.js -o dist/index.js",
  "dev": "babel-node src/index.js",
  "start": "node dist/index.js"
},
```

3. Write the main `src/index.js` file.

```js
'use strict';

async function print() {
  let a = await Promise.resolve('Yes');
  return a;
}

export default print;
```

