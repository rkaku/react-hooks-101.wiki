# actionTypes.ts

```tsx
export = {
  INCREMENT: 'INCREMENT',
  SET_COUNT: 'SET_COUNT'
} as const
```

# actionCreators.ts
actionTypes > actionCreators >> types
```tsx
import types from 'actionTypes'

export const increment = () => {
  return { type: types.INCREMENT }
}

export const setCount = (amount: number) => {
  return { type: types.SET_COUNT, payload: { amount } }
}
```

# creatorsToActions.ts

```tsx
type Unbox<T> = T extends { [K in keyof T]: infer U } ? U : never
export type creatorsToActions<T> = Unbox<ReturnTypes<T>>
```

# reducer.ts
actionTypes > rducer >> types

actionCreators > reducer >> * as creators

creatorsToActions > reducer >> { creatorsToActions }
```tsx
import types from 'actionTypes'
import * as creators from './actionCreators'
import { creatorsToActions } from './creatorsToActions'

type State = {
  count: number,
  unit: string
}

type Actions = creatorsToActions<typeof creators>

const initialState = (injects?: Partial<State>): State {
  return { count: 0, unit: 'pt', ...injects }
}

const reducer(state: State, action: Actions): State {
 switch (action.type) {
   case types.INCREMENT:
     return { ...state, count: state.count + 1 }
   case types.SET_COUNT:
     return { ...state, count: action.payload.amount }
   default:
     throw new Error()
  }
}

export { reducer, initialState }
```

# App.tsx
reducer > App >> { reducer, initialState }

actionCreator > App >> { increment }
```tsx
import React, { useReducer, useMemo, useCallback } from 'react'
import { reducer, initialState } from './reducer'
import { increment, setCount } from './actionsCreators'

type Props = {
  countLabel: string,
  onClickIncrement: () => void,
  reset: () => void
}

function Component: React.FC<Props>(props) {
  return (
    <>
      Count: { props.countLabel }
      <button onClick={ props.onClickIncrement }>+1</button>
      <button onClick={ props.reset }>:)</button>
    </>
  )
}

function Container: React.FC() {
  const [state, dispatch] = useReducer(reducer, initialState({ count: 0 })
  const countLabel =  useMemo(() => `${ state.count }`, [state])
  const onClickIncrement = useCallback(() => dispatch(increment()), [dispatch])
  const reset = useCallback(() => dispatch(setCount(0), [dispatch])
  return (
    <Component
      countLabel={ countLabel }
      onClickIncrement={ onClickIncrement }
      reset={ reset }
    />

export default Container
```