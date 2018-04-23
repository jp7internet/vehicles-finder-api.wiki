## Setup

```yarn init```

### Install Express & CORS middleware
```yarn add express cors```

* Edit index.js
```js
const express = require('express');
const cors = require('cors');

const app = express();
app.use(cors()); // Allow cross-domain calls to our API

app.get('/', (req, res) => res.send('Hello World!'));

app.listen(process.env.PORT || 3000, () => console.log(`Vehicles API listening on port ${process.env.PORT || 3000}!`));
```

##### Next step: [Routes](Routes)