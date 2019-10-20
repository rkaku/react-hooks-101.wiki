# useEffect

`useEffect(() => { localStorage.setItem('appWithRedux', JSON.stringify(state)) }, [state])`

`const appState = localStorage.getItem('appWithRedux')`

`const initialState = appState ? appState : { foo: [], bar: [] }`