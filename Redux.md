# Yarn Add

yarn add redux react-redux react-router-dom

# Hooks

```jsx
import { useSelector, useDispatch } from 'react-redux'


const selector = useSelector(state => state.selector)

const dispatch = useDispatch()

const store = useStore()
```

# State

```jsx
× state.balance => => => ○ state.fooReducer.balance

initialState = () => {
  return {
    balance: 0
  }
}
```

# Combine Reducers

```jsx
import { combineReducers } from 'redux'

import fooReducer from './foo'

export default combineReducers({ fooReducer })
```
