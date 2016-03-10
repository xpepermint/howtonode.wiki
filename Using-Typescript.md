Install the required packages.

```
npm install -g typescript@next typings
npm install --save-dev typescript@next typings
```

Create a new directory called `build` and add it to the `.gitignore` file.

Run `tsc --init` which initializes the TypeScript project and creates a `tsconfig.json` file. Open the file and add the variables below:

```json
{
  "compilerOptions": {
    "outDir": "build"
  },
  "exclude": [
    "typings/browser",
    "typings/browser.d.ts"
  ]  
}
```

We need to install typings for each external module that we will be using. Let's add a type definition for `node`. To do that run `typings install node --save --ambient`. Calling the `install` command will define the installed type definition into `typings.json` and the `typings` directory which we don't want to include into git so lets add it to the `.gitignore` file.

The last piece is to define project scripts. Open the `package.json` and define some scripts.

```json
{
  "scripts": {
    "tsc": "tsc",
    "tsc:watch": "tsc -w",
    "typings": "typings",
    "postinstall": "typings install",
  }
}
```
