# actionTypes.ts

```
export = {
  ACTION_TYPE: 'ACTION_TYPE'
} as const
```

# actionCreators.ts

```
import types from 'actionTypes'

export const foo = (value: bar) => {
  return { type: types.ACTION_TYPE, payload: { value } }
}
```

# reducer.ts

```
import types from 'actionTypes'
import * as creators from './actionCreators'
import { CreatorsToActions } from './creatorsToActions'

type State = {
  foo: bar
}

type Actions = CreatorsToActions<typeof creators>

const initialState = (injects?: Partial<State>): State {
  return { baz: init, ...injects }
}

const reducer(state: State, action: Actions): State {
 switch (action.type) {
   case types.ACTION_TYPE:
     return { ...state, foo: state.bar + baz }
   default:
     throw new Error()
  }
}

export { reducer, initialState }
```










