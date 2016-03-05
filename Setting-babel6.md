Install the required packages.

```
npm install --save-dev babel-cli babel-core babel-plugin-transform-runtime babel-preset-es2015 babel-preset-stage-0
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
  "clear": "rm -Rf dist",
  "prebuild": "mkdir -p dist",
  "build": "babel src/index.js -o dist/index.js",
  "dev": "babel-node src/index.js",
  "start": "node dist/index.js"
},
```

Write the main `src/index.js` file.

```js
async function delayed() {
  return 1;
}

delayed().then(res => {
  console.log(res);
}).catch(err => {
  console.log(err);
});
```

