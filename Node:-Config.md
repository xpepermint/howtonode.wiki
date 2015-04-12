It is recommended to have project settings separated from the code. The [node-config](https://github.com/lorenwest/node-config) package will help us do that. 

Install dependencies.

```
npm install --save config
```

Create configuration files.

```
mkdir config
echo "module.exports = { secret: 'a8sdhkj1' };" >> ./config/default.js
echo "module.exports = {};" >> ./config/development.js
echo "module.exports = {};" >> ./config/production.js
```

You can now access configuration key anywhere.

```
var config = require('config');

if (config.has('secret')) {
  console.log('Project secret:', config.has('secret'));
}
```

Go to [node-config](https://github.com/lorenwest/node-config) page for details.