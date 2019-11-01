# Yarn Add

yarn add redux react-redux react-router-dom

# Store

```jsx
import { useSelector, useDispatch } from 'react-redux'


const selector = useSelector(state => state.selector)

const dispatch = useDispatch()

const store = useStore()
```


# Redux with Hooks

```jsx
import { combineReducers } from 'redux'

import fooReducer from './foo'

export default combineReducers({ fooReducer })
```

```jsx
const [state, dispatch] = useReducer(reducer, initialStateObject, initializeMethod)

× state => => => ○ state.fooReducer

x initialState = {} or []

initialStateObject = { fooReducer: {} }

initialState = () => {
  return {
    balance: 0
  }
}
```

