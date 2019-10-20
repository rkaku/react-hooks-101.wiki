# useState

`const [state , setState] = useState(props);`

`const { foo, bar } = state`

`const reset = () => { setState(props) }`

`<input value={ foo } onChange={ e => setState({ ...state, foo: e.target.value }) />`

`<button onClick={ () => setState({ ...state, bar: bar + 1 })>+1</button>` 

# 
``