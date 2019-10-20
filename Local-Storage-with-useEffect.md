# useEffect

`const appState = localStorage.getItem('appWithHooks')`

`const initialState = appState ? appState : { foo: [], bar: [] }`

`useEffect(() => { localStorage.setItem('appWithHooks', JSON.stringify(state)) }, [state])`
