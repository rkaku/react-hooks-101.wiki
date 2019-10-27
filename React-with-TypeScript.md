### rfc

### cmmb

### clg

### shift + command + p

### control + option + b

### shift + command + f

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
const addTodo = (text:string) => {
  const newTodos:ITodo[] = [..todos, { text, complete: false }]













