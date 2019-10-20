# useEffect

`const appState = localStorage.getItem('appWithHooks')`

`const initialState = appState ? JSON.parse(appState) : { foo: [], bar: [] }`

`useEffect(() => { localStorage.setItem('appWithHooks', JSON.stringify(state)) }, [state])`
