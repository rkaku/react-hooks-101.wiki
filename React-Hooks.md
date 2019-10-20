# useState

`const [state , setState] = useState(props);`

`const { foo, bar } = state`

`const reset = () => { setState(props) }`

`<button onClick={ () => setState({ ...state, foo: foo + 1 })>+1</button>` 

`<input value={ bar } onChange={ e => setState({ ...state, bar: e.target.value }) />`

# useEffect

`useEffect(() => { console.log(('componentDidMount or componentDidUpdate') })`

`useEffect(() => { console.log(('componentDidMount') }, [])`

`useEffect(() => { console.log(('callback for foo') }, [foo])`

# use








