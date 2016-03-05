# Initializing Project

Create app directory.

```
mkdir myapp
cd myapp
```

Initialize the project by generating `package.json` file and git repository.

```
npm init .
git init .
```

Create a README file.

```
touch README.md
```

Create `.gitignore` file with the list of files and folders to ignore.

```
.DS_Store
node_modules
```

Do the initial commit.

```
git add .
git commit -m 'project initialized'
git push origin master
```

# Installing TypeScript

Install the required packages.

```
npm install -g typescript@next typings
npm install --save-dev typescript@next typings
```

Create a new directory called `build`. Run `tsc --init` and `typings init` to create the required configuration files. Open `tsconfig.json` and make changes as shown below.

```json
{
  "compilerOptions": {
    "target": "es6",
    "outDir": "build"
  }
}
```

Open `package.json` and add scripts.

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

Add `typings` and `build` directories to the `.gitignore` file.

# HelloWorld Application

Create the main application file `src/index.ts` with some code.

```js
console.log('Hello World!');
```

Install dependencies.

```
npm intall --save-dev nodemon concurrently
```

Change the `package.json` file as shown below.

```json
{
  "main": "build/index.js",
  "scripts": {
    "start": "node build",
    "dev:start": "nodemon build",
    "dev": "concurrently \"npm run tsc:watch\" \"npm run dev:start\"",
  },
}
```

Start developing by running `npm run dev`.
