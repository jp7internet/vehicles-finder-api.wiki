## Introduction

* Example of API call, it will filter by slug, not by _id:
  * http://localhost:3000/vehicles/filters?make=fiat&model=argo&color=preto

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
      res.send({ // respond with an object
        makes,
        models,
        colors
      });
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
      res.send({ // respond with an object
        makes,
        models,
        colors
      });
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
- function facetAggregate(model, foreignField) {
+ function facetAggregate(model, foreignField, criteria) {
+   const vehiclesCriteria = {};
+   for (key in criteria) {
+     vehiclesCriteria['vehicles.'+key] = criteria[key];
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
    return getCriteria(req.query) // Reuse criteria builder from "search"
      .then(criteria => {
        return Promise.all([
          facetAggregate(Make, 'make', except(criteria, ['make', 'model'])),
          facetAggregate(Model, 'model', except(criteria, ['model'])),
          facetAggregate(Color, 'color', except(criteria, ['color'])),
        ]);
      })
      .then(([makes, models, colors]) => {
        res.send({
          makes,
          models,
          colors
        });
      })
  }
...
// Remove exceptProps from the object
function except(obj, exceptProps) {
  const clone = {...obj};
  for (prop of exceptProps) {
    delete clone[prop];
  }
  return clone;
}
...
```

## Putting It Together

* Edit controllers/vehicles_controller.js

```js
...
  filters: (req, res, next) => {
    return getCriteria(req.query)
      .then(criteria => {
        return Promise.all([
          facetAggregate(Make, 'make', except(criteria, ['make', 'model'])),
          facetAggregate(Model, 'model', except(criteria, ['model'])),
          facetAggregate(Color, 'color', except(criteria, ['color'])),
        ]);
      })
      .then(([makes, models, colors]) => {
        res.send({
          makes,
          models,
          colors
        });
      })
      .catch(err => next(err));
  }
...

function except(obj, exceptProps) {
  const clone = {...obj};
  for (prop of exceptProps) {
    delete clone[prop];
  }
  return clone;
}

function facetAggregate(model, foreignField, criteria) {
  const vehiclesCriteria = {};
  for (key in criteria) {
    vehiclesCriteria['vehicles.'+key] = criteria[key];
  }
  return model.aggregate()
    .lookup({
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
    .project({
      slug: 1,
      name: 1
    })
    .sort('name');
}
...
```