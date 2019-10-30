- Custom Hook
  - loading
  - error
  - data
- Reducer
  - initialState
  - SUCCESS
  - createContext
- Container
  - useReducer
  - storeContext
  - useContext

```tsx
rfc / cmmb / clg
```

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
      <div
        style={ { textDecoration: todo.complete ?
          'line-through' : ''
        } }
      >
        { todo.text }
      </div>
      <button type='button' onClick={ ():void => completeTodo(index) }>
        { ' ' }
        { todo.complete ? 'Imcomplete' : 'Complete' }
        { ' ' }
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
const removeTodo = { index:number }:void = {
  const newTodos:ITodo[] = [...todos]
  newTodos.splice(index, 1)
  setTodo(newTodos)
}
```

```tsx
<button
  type='button'
  onClick={ ():void => removeTodo(index) }>
>
&times;
</button>
```











