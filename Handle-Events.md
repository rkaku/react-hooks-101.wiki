# App

```
const [list, setList] = useState(initList)
```

# Map

```
list.map(value, index) => {
  return <Item key={ index } item={ value } />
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
    <h3 onDoubleClick={ onDoubleClick }>{ item.name }</h3>
)}
```





