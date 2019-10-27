```jsx
const [list, setList] = useState(initList)
const [draggedItem, setDraggedItem] = useState(null)
```

```jsx
function onDragStartHandle(event, index) {
  setDraggedItem(list[index])

  event.dataTransfer.effectAllowed = "move"
  event.dataTransfer.setData('text/html', event.target.parentNode)
  event.dataTransfer.setDragImage(event.target.parentNode, 20, 20)
}
```

```jsx
function onDragOverHandle(index) {
  const draggedOverItem = list[index]

  if (draggedOverItem === draggedItem) {
    return
  }

  const items = list.filter( item => item !== draggedItem)
  items.splice(index, 0, draggedItem)
  setList(items)
}
```

```jsx
{
  list.map(item, index) => {
    return (
      <li key={ index }
          className="item-style"
          onDragOver={ () => {
            onDragOverHandle(index)
          }
      >
        <div
          draggable
          onDragStart={ (event) => {
            onDragStartHandle(event, index)
          }
        </div>
      </li>
    )
  }
}
```

# Array.splice()

```jsx
const deletedItems = array.splice(start, deleteCount, item)
```








