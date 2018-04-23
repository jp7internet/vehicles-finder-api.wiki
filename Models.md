* Install Mongoose library to model objects from MongoDB

```
yarn add mongoose
```

* Edit index.js
```diff
const express = require('express');
const cors = require('cors');
const vehiclesController = require('./controllers/vehicles_controller');
+ const mongoose = require('mongoose');
+ mongoose.connect('mongodb://localhost/vehicles');
...
```


##### Next step: [X](X)