# useEffect

`useEffect(() => { localStorage.setItem('appWithHooks', JSON.stringify(state)) }, [state])`

`const appState = localStorage.getItem('appWithHooks')`

`const initialState = appState ? appState : { foo: [], bar: [] }`