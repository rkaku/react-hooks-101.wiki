yarn add @testing-library/react react-test-renderer jest-dom

# yarn add @testing-library/react

# yarn add react-test-renderer

# yarn add jest-dom

# \_\_test__

```
import React from 'react'
import ReactDom from 'react-dom'
import Button from './../button'
import { render } from '@testing-library/react'
import "jest-dom/extend-expect"
```

```
it ("renders without crashing", () => {
  const div = document.createElememt("div")

  ReactDOM.render(<Button></Button>, div)
})
```

```
it ("renders button correctly", () => {
  const { getByTestId } = render(<Button label="click me please"></Button>)
  expect(getByTestId('button')).toHaveTextContent("click me please")
})
```
















