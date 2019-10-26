# App

```
const [list, setList] = useState(initList)
```

# Map

```
list.map(value, index) => {
  return (
    <Item
      key={ `${ index }${ value.name }${ value.calorie }` }
      item={ value }
      filterHandle={ filterHandle }
      editableHandle={ editableHandle }
      keyPressHandle={ keyPressHandle }
      index={ index }
    />
}
```

# Filter

```
const filteredList = list.filter(value) => {
  return value.calorie < 100
}
```

# console.dir(event.target.foo)

```
const filteredList = list.filter(value) => {
  return value.foo !== event.target.foo
}
```

# onDoubleClick(event)

```
const [editable, setEditable] = useState(false)

{
  editable ? (
    <input type="text" defaultValue={ item.name } />
    ) : (
    <h3 onDoubleClick={ editableHandle }>{ item.name }</h3>
  )
}

function editableHandle() {
  setEditable(true)
}
```

# onKeyPress

event.key

```
{
  <input
    type="text"
    onKeyPress={ (event) => keyPressHandle(event, index) }
    defaultValue={ item.name }
  >
}

function keyPressHandle(event, index) {
  if (event.key === "Enter") {
    setEditable(!editable)
    const copyList = [...list]
    copyList[index].name = event.target.value
  }
}
```

# src/hooks/useList.js

```
function useList(initialState) {
  const [list, setList] = useState(initialState)

  return {
    list,
    removeItem(foo) { // event.target.foo
      const filteredList = list.filter(value => value.foo !== foo)
      setList(filteredList)
    },
    saveItem(index, newValue) { // event.target.value
      const copyList = [...list]
      copyList[index].foo = newValue 
    }
  }
}
```

```
const [list, removeItem, saveItem] = useList(initialState)
```

# onChange onSubmit

```
<form onSubmit={ handleSubmit }>

<input
  type={ text }
  value={ foo }
  onChange={ handleFooChange }
/>

<select
  value={ bar }
  onChange={ handleBarChange }
>
```

```
const [foo, setFoo] = useState("defaultHoge")
const [bar, setBar] = useState("defaultHuga")

function submitHandle() {
}

function handleFooChange(event) {
  setFoo(event.target.value)
}
```

# useRef

```
const fooRef = useRef()
const barRef = useRef()
const bazRef = useRef()
const submitRef = useRef()

useEffect(() => {
  fooRef.current.focus()
}, [])
```

```
function keyPressHandle(event) {
  if (event.keyCode === 13) {
    if (event.targe.id === "fooInput") {
      barRef.current.focus()
    },
    if (event.targe.id === "barInput") {
      bazRef.current.focus()
    },
    if (event.targe.id === "buzInput") {
      submitRef.current.focus()
    }
  }
}
```

```
<input
  ref={ fooRef }
  onKeyDown={ keyPressHandle }
  type="text"
  id="fooInput"
/>

<input
  ref={ bazRef }
  onKeyDown={ keyPressHandle }
  type="checkbox"
  id="buzInput"
/>

<button
  ref={ submitRef }
  onKeyDown={ keyPressHandle }
  onSubmit={ submitHandle }
  id="submitButton"
>Submit</button>
```

# Forwarding refs

```
const fooRef = useRef(null)
const barRef = useRef(null)

useEffect(() => {
  fooRef.current.focus()
, []}

function fooKeyDownHandle(event) {
  if (event.key === "Enter") {
    bar.current.focus()
  }
}

<Input
  refForward={ fooRef }
  onKeyDownHandle={ fooKeyDownHandle }
  placeholderLabel={}
>
</Input>
```


```
function Input() {
  return (
    <input
      ref={ refForward }
      onKeyDown={ onKeyDownHandle }
      placeholder={ placeholderLabel }
      type="text"
  )
}

React.forwardRef(Input)
```

```
const forwardingRef = React.createRef()
<FancyButton forwardedRef={forwardingRef}>Click me!</FancyButton>


const FancyButton = React.forwardRef((props, forwardedRef) => (
  <button ref={forwardedRef} className="FancyButton">
    {props.children}
  </button>
))
```