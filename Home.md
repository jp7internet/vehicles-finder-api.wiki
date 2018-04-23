
## Setup

```yarn init```

### Install Express & CORS middleware
```yarn add express cors```

* Edit index.js
```js
const express = require('express');
const cors = require('cors');

const app = express();
app.use(cors()); // Allow cross-domain calls to our API

app.get('/', (req, res) => res.send('Hello World!'));

app.listen(process.env.PORT || 3000, () => console.log(`Vehicles API listening on port ${process.env.PORT || 3000}!`));
```

### Add routes and controllers
* Edit index.js
```diff
const express = require('express');
const cors = require('cors');
+ const vehiclesController = require('./controllers/vehicles_controller');

const app = express();
app.use(cors()); // Allow cross-domain calls to our API

app.get('/', (req, res) => res.send('Hello World!'));
+ app.get('/vehicles/search', vehiclesController.search);
+ app.get('/vehicles/filters', vehiclesController.filters);

app.listen(process.env.PORT || 3000, () => console.log(`Vehicles API listening on port ${process.env.PORT || 3000}!`));
...
```

* Edit controllers/vehicles_controller.js
```js
const vehiclesController = {
  search: (req, res, next) => {
    res.send('Hello from /vehicles/search');
  },
  filters: (req, res, next) => {
    res.send('Hello from /vehicles/filters');
  }
};

module.exports = vehiclesController;
```