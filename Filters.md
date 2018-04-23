## Introduction

* Example of API call, it will filter by slug, not by _id:
  * http://localhost:3000/vehicles/filters?make=fiat&model=argo&color=preto
* API must return only values that exist whithin the current search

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

* Filter makes to existing vehicles' makes (equivalent to SQL JOIN)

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


## Putting It Together

* Edit controllers/vehicles_controller.js

```js
...
  filters: (req, res, next) => {
    return getCriteria(req.query)
      .then(criteria => {
        const aggregates = [
          facetAggregate(Make, 'make', except(criteria, ['make', 'model'])),
          facetAggregate(Model, 'model', except(criteria, ['model'])),
          facetAggregate(Color, 'color', except(criteria, ['color'])),
        ];
        return Promise.all(aggregates);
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