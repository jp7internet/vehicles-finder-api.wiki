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