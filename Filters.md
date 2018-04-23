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
```