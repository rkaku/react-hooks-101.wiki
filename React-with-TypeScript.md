### rfc / cmmb / clg

##### shift + command + p

##### control + option + b

##### shift + command + f

# Hooks
 
```tsx
function App():JSX.Element {
}
```

```tsx
const [value, setValue] = useState<string>('')
```

```tsx
type formElem = React.FormEvent<HTMLFromElement>

const handleSubmit = (event:FormElem):void => {
  event.preventDefault()
  addTodo(value)
  setValue('')
}
```

```tsx
interface ITodo {
  test:string
  complete:boolean
}

const [todos, setTodos] = useState<ITodo>([])
```

```tsx
const addTodo = (text:string):void => {
  const newTodos:ITodo[] = [..todos, { text, complete: false }]
  setTodos(newTodos)
}
```

```tsx
{
  todos.map((todo:ITodo, index:number) => (
    <Fragment key={ index }>
      <div>{ todo.text }</div>
      <button type='button' onClick={ () => completeTodo(index) }>
        { todo.complete ? 'Imcomplete' : 'Complete' }
      </button>
    </Fragment>
   ))
}
```

```tsx
const completeTodo = (index:number):void => {
  const newTodos:ITodo[] = [...todos]
  newTodos[index].complete = !newTodos[index].complete
  setTodos(newTodos)
}
```

```tsx

```













