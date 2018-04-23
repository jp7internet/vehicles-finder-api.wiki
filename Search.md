## Introduction

* Example of API call, it will filter by slug, not by _id: 
  * http://localhost:3000/vehicles/search?make=fiat&model=argo&color=preto

* Edit controllers/vehicles_controller.js:
```js
...
const vehiclesController = {
  search: (req, res, next) => {
    console.log(req.query);
...
```
Console will show: 
```js
{
    make: 'fiat',
    model: 'argo',
    color: 'preto'
}
```
* Retrieving all vehicles
```js
const Vehicle = require('../models/vehicle');
const Make = require('../models/make');
const Model = require('../models/model');
const Color = require('../models/color');
const Version = require('../models/version');
...
const vehiclesController = {
  search: (req, res, next) => {
      const criteria = {}; // empty criteria: any vehicle
      return Vehicle.find(criteria)
        .populate(['make', 'model', 'version'])
        .then(vehicles => res.send(vehicles));
  },
...
```
* Building criteria
```js
...
const vehiclesController = {
  search: (req, res, next) => {
      const criteria = {}; // empty criteria: any vehicle
      return Make.findOne({ slug: query.make }) // find a make with this slug
        .then(make => {
          criteria.make = make._id; // filter vehicles with this make's _id
          return Vehicle.find(criteria)
            .populate(['make', 'model', 'version']);
       })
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
const Version = require('../models/version');

const vehiclesController = {
  search: (req, res, next) => {
    return getCriteria(req.query)
       .then(criteria => {
         return Vehicle.find(criteria)
           .limit(req.query.limit ? parseInt(req.query.limit) : 20) // proper pagination is not included
           .populate(['make', 'model', 'version']);
       })
       .then(vehicles => res.send(vehicles))
       .catch(err => next(err));
  },
  filters: (req, res, next) => {
    res.send('Hello from /vehicles/filters');
  }
};

// Build Criteria from query params
async function getCriteria(query) {
  const criteria = {};
  // Convert Slugs to IDs
  if (query.make) {
    const make = await Make.findOne({ slug: query.make });
    criteria.make = make ? make._id : undefined;
  }
  if (query.model) {
    const model = await Model.findOne({ slug: query.model });
    criteria.model = model ? model._id : undefined;
  }
  if (query.color) {
    const color = await Color.findOne({ slug: query.color });
    criteria.color = color ? color._id : undefined;
  }
  return criteria;
}

module.exports = vehiclesController;
```

##### Next step: [Filters](Filters)