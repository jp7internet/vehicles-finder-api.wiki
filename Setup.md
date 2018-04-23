```yarn init```

## Install Express & CORS middleware
```yarn add express cors```

* Edit index.js
```js
const express = require('express');
const cors = require('cors');

const app = express();
app.use(cors()); // Allow cross-domain calls to our API

app.get('/', (req, res) => res.send('Hello World!'));

app.listen(3000, () => console.log(`Vehicles API listening on port 3000`));
```

##### Next step: [Routes](Routes)