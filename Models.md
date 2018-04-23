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

* Add models/color.js
```js
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

const colorSchema = new Schema({
  name: {
    type: String,
    required: true,
    text: true
  },
  slug: {
    type: String,
    unique: true
  }
});

module.exports = mongoose.model('color', colorSchema);
```
* Add models/make.js
```js
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

const makeSchema = new Schema({
  name: {
    type: String,
    required: true,
    text: true
  },
  slug: {
    type: String,
    unique: true
  }
});

module.exports = mongoose.model('make', makeSchema);

```
* Add models/model.js
```js
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

const modelSchema = new Schema({
  name: {
    type: String,
    required: true,
    text: true
  },
  slug: {
    type: String,
    unique: true
  }
});

module.exports = mongoose.model('model', modelSchema);
```
* Add models/vehicle.js
```js
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

const photoSchema = new mongoose.Schema({
  url: String
});

const vehicleSchema = new Schema({
  photos: [photoSchema],
  version: {
    type: Schema.Types.ObjectId,
    ref: 'version',
  },
  model: {
    type: Schema.Types.ObjectId,
    ref: 'model',
    index: true
  },
  make: {
    type: Schema.Types.ObjectId,
    ref: 'make',
    index: true
  },
  color: {
    type: Schema.Types.ObjectId,
    ref: 'color',
    index: true
  },
});

module.exports = mongoose.model('vehicle', vehicleSchema);
```
* Add models/version.js
```js
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

const versionSchema = new Schema({
  name: {
    type: String,
    required: true,
    text: true
  }
});

module.exports = mongoose.model('version', versionSchema);
```

##### Next step: [Search](Search)