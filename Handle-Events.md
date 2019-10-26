# App

```
const [list, setList] = useState(initList)
```

# Map

```
list.map(value, index) => {
  return (
    <Item
      key={ index }
      item={ value }
      filterHandle={ filterHandle }
      editableHandle={ editableHandle }
      keyPressHandle={ keyPressHandle }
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

function keyPressHandle(event) {
  if (event.key === "Enter") {
    setEditable(false)
  }
}
```










