# useState

`const [state , setState] = useState(props);`

`const { foo, bar } = state`

`const reset = () => { setState(props) }`

`<button onClick={ () => setState({ ...state, bar: foo + 1 })>+1</button>` 

`<input value={ bar } onChange={ e => setState({ ...state, bar: e.target.value }) />`

# useEffect

``