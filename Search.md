* Edit controllers/vehicles_controller.js

```diff
const vehiclesController = {
  search: (req, res, next) => {
-    res.send('Hello from /vehicles/search');
+    return getCriteria(req.query)
+       .then(criteria => {
+         return Vehicle.find(criteria)
+           .limit(req.query.limit ? parseInt(req.query.limit) : 20) // proper pagination is not included
+           .populate(['make', 'model', 'version']);
+       })
+       .then(vehicles => res.send(vehicles))
+       .catch(err => next(err));
  },
  filters: (req, res, next) => {
    res.send('Hello from /vehicles/filters');
  }
};

+ // Build Criteria from query params
+ async function getCriteria(query) {
+   const criteria = {};
+  // Convert Slugs to IDs
+  if (query.make) {
+    const make = await Make.findOne({ slug: query.make });
+    criteria.make = make ? make._id : undefined;
+  }
+  if (query.model) {
+    const model = await Model.findOne({ slug: query.model });
+    criteria.model = model ? model._id : undefined;
+  }
+  if (query.color) {
+    const color = await Color.findOne({ slug: query.color });
+    criteria.color = color ? color._id : undefined;
+  }
+  return criteria;
+}

module.exports = vehiclesController;
```