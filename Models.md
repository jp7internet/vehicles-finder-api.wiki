* Install Mongoose library to model objects from MongoDB

```
yarn add mongoose
```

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
```


##### Next step: [X](X)