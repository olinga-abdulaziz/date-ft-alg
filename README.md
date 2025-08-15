
# date-ft-alg
Javascript package to formart date and time

use mdy("/", date) to format date in slash eg. 08/15/2025
use dmy("/", date) to format date in slash eg. 15/08/2025
use ymd("/", date) to format date in slash eg. 2025/08/15

use mdy("-", date) to format date in dash eg. 08-15-2025
use dmy("-", date) to format date in dash eg. 15-08-2025
use ymd("-", date) to format date in dash eg. 2025-08-15

## Installation

```bash
npm install date-ft-alg
```

## Usage

```javascript
const { mdy, dmy, ymd } = require('date-ft-alg');

const date = new Date();
// formarts in slash eg. 15/08/2025
console.log(mdy("/", date)); 
console.log(dmy("/", date)); 
console.log(ymd("/", date)); 

// formarts in dash eg. 15-08-2025

console.log(mdy("-", date)); 
console.log(dmy("-", date)); 
console.log(ymd("-", date)); 

```
