## Introduction

* Naive query, just return all values:
```js
...
filters: (req, res, next) => {
  return Promise.all([
    Make.find(), // no criteria: retrieve all records
    Model.find(),
    Color.find()
  ])
  .then(([makes, models, colors]) => { // array destructuring
    res.send({ makes, models, colors }); // respond with an object
  })
}
...
```

* Filter only the makes that appear in vehicles (equivalent to a INNER JOIN in SQL)

```js
...
filters: (req, res, next) => {
  return Promise.all([
    facetAggregate(Make, 'make'),
    facetAggregate(Model, 'model'),
    facetAggregate(Color, 'color'),
  ])
  .then(([makes, models, colors]) => { // array destructuring
    res.send({ makes, models, colors }); // respond with an object
  })
}
...
function facetAggregate(model, foreignField) {
  return model.aggregate()
    .lookup({  // similar to SQL JOIN
      from: 'vehicles',
      localField: '_id',
      foreignField: foreignField,
      as: 'vehicles'
    })
    .match({ // filtering makes that were assigned to a vehicle
      vehicles: {
        $ne: [], // not empty
      },
    })
    .project({ // return only the properties we need
      slug: 1,
      name: 1
    })
    .sort('name');
}
...
```

## Interaction Between Filters

* Filters affect each other:
  * Make filters down Model and Color
  * Model filters down Color
  * Color filters down Make and Model

* Which is the equivalent of saying:
  * Make is not filtered by itself or by Model
  * Model is not filtered by itself
  * Color is not filtered by itself


Modify facetAggregate() to receive criteria for Vehicles:

```diff
+ const mongoose = require('mongoose');
...
- function facetAggregate(model, foreignField) {
+ function facetAggregate(model, foreignField, criteria) {
+   const vehiclesCriteria = {};
+   for (key in criteria) {
+     vehiclesCriteria['vehicles.'+key] = mongoose.Types.ObjectId(criteria[key]);
+   }
  return model.aggregate()
    .lookup({  // similar to SQL JOIN
      from: 'vehicles',
      localField: '_id',
      foreignField: foreignField,
      as: 'vehicles'
    })
    .match({ // filtering makes that were assigned to a vehicle
      vehicles: {
        $ne: [], // not empty
      },
+     ...vehiclesCriteria
    })
    .project({ // return only the properties we need
      slug: 1,
      name: 1
    })
    .sort('name');
}
```

Pass the applicable subset of criteria:

```js
...
  filters: (req, res, next) => {
    const criteria = _.pick(req.query, ['make', 'model', 'color']);
    return Promise.all([
        facetAggregate(Make, 'make', _.omit(criteria, ['make', 'model'])),
        facetAggregate(Model, 'model', _.omit(criteria, ['model'])),
        facetAggregate(Color, 'color', _.omit(criteria, ['color'])),
      ])
      .then(([makes, models, colors]) => {
        res.send({ makes, models, colors });
      })
  }
...
```

## Putting It Together

* Edit controllers/vehicles_controller.js

```js
...
  filters: (req, res, next) => {
    const criteria = _.pick(req.query, ['make', 'model', 'color']);
    return Promise.all([
      facetAggregate(Make, 'make', _.omit(criteria, ['make', 'model'])),
      facetAggregate(Model, 'model', _.omit(criteria, ['model'])),
      facetAggregate(Color, 'color', _.omit(criteria, ['color'])),
    ])
    .then(([makes, models, colors]) => { // array destructuring
      res.send({ makes, models, colors });
    })
    .catch(err => next(err));
  }
...

function facetAggregate(model, foreignField, criteria) {
  const vehiclesCriteria = {};
  for (key in criteria) {
    vehiclesCriteria['vehicles.'+key] = mongoose.Types.ObjectId(criteria[key]);
  }
  return model.aggregate()
    .lookup({ // similar to SQL JOIN
      from: 'vehicles',
      localField: '_id',
      foreignField: foreignField,
      as: 'vehicles'
    })
    .match({
      vehicles: {
        $ne: [], // not empty
      },
      ...vehiclesCriteria
    })
    .project({ // select returning properties
      slug: 1,
      name: 1
    })
    .sort('name');
}
...
```