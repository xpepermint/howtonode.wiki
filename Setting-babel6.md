Install the required packages.

```
npm i --save-dev concurrently
npm i --save-dev babel-cli babel-core babel-plugin-transform-runtime babel-preset-es2015 babel-preset-stage-0
```

Create `.babelrc` and add configuration.

```
{
  "presets": [
    "es2015",
    "stage-0"
  ],
  "plugins": ["transform-runtime"]
}
```

Open `./packages.json` file and define scripts.

```
"scripts": {
  "build:init": "mkdir -p build",
  "build:clear": "rm -Rf build",
  "build:setup": "npm run build:clear; npm run build:init",
  "build:watch": "babel src/index.js -o build/index.js -w",
  "build": "babel src/index.js -o build/index.js",
  "start:dev": "npm run build:setup; npm run build; concurrently \"npm run build:watch\" \"nodemon -w build\"",
  "start": "node build/index.js",
```

Write the main `src/index.js` file.

```js
async function delayed() {
  return 'Hello World!';
}

delayed().then(res => {
  console.log(res);
}).catch(err => {
  console.log(err);
});
```

