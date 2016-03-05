Install the required packages.

```
npm i --save-dev concurrently
npm i --save-dev babel-cli babel-preset-node5
```

Create `.babelrc` and add configuration.

```
{
  "presets": ["node5"]
}
```

Open `./packages.json` file and modify variables as shown below.

```
{
  "main": "build/index.js",
  "scripts": {
    "build:init": "mkdir -p build",
    "build:clear": "rm -Rf build",
    "build:setup": "npm run build:clear; npm run build:init",
    "build:watch": "babel src/index.js -o build/index.js -w",
    "build": "babel src/index.js -o build/index.js",
    "start:dev": "npm run build:setup; npm run build; concurrently \"npm run build:watch\" \"nodemon -w build\"",
    "start": "node build/index.js",
}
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

Add `build` directory to the `.gitignore` file.

Run `npm run start:dev` to start developing.
