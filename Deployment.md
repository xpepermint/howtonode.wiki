# Remote Server

Let’s first configure the remote server. First make sure that `node`, `npm` and `git` commands are installed. Then install the `pm2` package which will handle node processes.

```
npm install -g pm2
```

Verify that your remote server has the permission to git clone the repository that we will use in configuration that follows. 

Generate upstart script thus pm2 will start at boot time.

```
pm2 startup
```

# Development Machine

Install the package on the development machine.

```
npm install -g pm2
```

Create a configuration file `ecosystem.json` inside your project’s root folder and add the configuration which should like the one below.

```
{
  "apps": [{
    "name": "API",
    "script": "bin/api",
    "env": {
    },
    "env_production": {
      "NODE_ENV": "production"
    }
  }],

  "deploy": {
    "production" : {
      "user": "root",
      "host": "apzetratest",
      "ref": "origin/master",
      "repo": "git@bitbucket.org:xpepermint/pm2app.git",
      "path": "/var/www/pm2app",
      "max_memory_restart": "200M",
      "post-deploy": "pm2 startOrRestart ecosystem.json --env production -i 2"
    }
  }
}
```

Deploy for the first time.

```
pm2 deploy production setup
```

[Usefull commands]:

```
// deploy 
pm2 deploy production
// execute server command
pm2 deploy production exec 'pm2 list'
```