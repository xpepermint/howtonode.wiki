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