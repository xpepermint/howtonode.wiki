This piece of info is especially important when building Graphql.

```js
const {MyType} = require('./types');
function echo() { return MyType };

// IS NOT EQUAL TO

import {MyType} from './types';
function echo() { return MyType };
// OR
const types = require('./types');
function echo() { return types.MyType };
```

The difference is that the `require` method loads variables immediately where the `import` saves a reference to that value. The #1 won't work in case you have encounter the circular dependency loop but the #2 will work.

When building GraphQL, always use ES6 syntax!