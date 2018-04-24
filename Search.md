## Introduction

* Retrieving all vehicles
```js
const Vehicle = require('../models/vehicle');
const Make = require('../models/make');
const Model = require('../models/model');
const Color = require('../models/color');
...
const vehiclesController = {
  search: (req, res, next) => {
      const criteria = {}; // empty criteria: any vehicle
      return Vehicle.find(criteria)
        .populate(['make', 'model', 'color'])
        .then(vehicles => res.send(vehicles));
  },
...
```


* Example of API call: 
  * http://localhost:3000/vehicles/search?5ab168607fd0621321b0c80e&model=5ab168607fd0621321b0c80f&color=5ab168607fd0621321b0c811

* Output from console.log(req.query): 

```js
{
    make: '5ab168607fd0621321b0c80e',
    model: '5ab168607fd0621321b0c80f',
    color: '5ab168607fd0621321b0c811'
}
```
* Install Lodash to pick only the filters we defined:

```
yarn add lodash
```

* Find vehicles with criteria
```js
...
const _ = require('lodash');
...
const vehiclesController = {
  search: (req, res, next) => {
      const criteria = _.pick(req.query, ['make', 'model', 'color']); // won't pick undefined values
      return Vehicle.find(criteria)
        .populate(['make', 'model', 'color'])
        .then(vehicles => res.send(vehicles));
  },
...
```

## Putting It Together
* Edit controllers/vehicles_controller.js

```js
const Vehicle = require('../models/vehicle');
const Make = require('../models/make');
const Model = require('../models/model');
const Color = require('../models/color');
const _ = require('lodash');

const vehiclesController = {
  search: (req, res, next) => {
    const criteria = _.pick(req.query, ['make', 'model', 'color']);

    return Vehicle.find(criteria)
      .limit(parseInt(req.query.limit) || 20) // only a draft for pagination
      .populate(['make', 'model', 'color'])
      .then(vehicles => res.send(vehicles))
      .catch(err => next(err));
  },
  filters: (req, res, next) => {
    res.send('Hello from /vehicles/filters');
  }
};

module.exports = vehiclesController;
```

##### Next step: [Filters](Filters)