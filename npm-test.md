yarn add @testing-library/react react-test-renderer jest-dom

# yarn add @testing-library/react

# yarn add react-test-renderer

# yarn add jest-dom

# __test__

```
import React from 'react'
import ReactDom from 'react-dom'
import Button from './../button'
```

```
if ("renders without crashing", () => {
  const div = document.createElememt("div")

  ReactDOM.render(<Button></Button>, div)
})
```

















