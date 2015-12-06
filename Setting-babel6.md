1. Install the required packages.

```
npm install --save-dev babel-cli babel-core babel-plugin-transform-runtime babel-preset-es2015 babel-preset-stage-0
```

2. Create `.babelrc` and add configuration.

```
{
  "presets": [
    "es2015",
    "stage-0"
  ],
  "plugins": ["transform-runtime"]
}
```

3. Open `./packages.json` file and define scripts.

```
"scripts": {
  "clear": "rm -Rf dist",
  "prebuild": "mkdir -p dist",
  "build": "babel src/index.js -o dist/index.js",
  "dev": "babel-node src/index.js",
  "start": "node dist/index.js"
},
```

4. Write the main `src/index.js` file.

```js
'use strict';

async function print() {
  let a = await Promise.resolve('Yes');
  return a;
}

export default print;
```

