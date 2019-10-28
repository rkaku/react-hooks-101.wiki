```ts
function getFormattedValue(value: number, unit: string | null = null) {
  const _value = value.toFixed(1)

  if (unit === null) return `${ _value }`

  return `${ value.roFixed(1) } ${ unit.utoUpperCase() }`
}
```

```ts
registerUser({
  ...{
    name: 'Taro',
    age: 26,
    gender: 'male'
  }
})
```

```ts
type State = {
  readonly id: number
  name: string
}


const state: Readonly<State> = {
  id: 1,
  name: 'Taro'
}


const frozenState = Object.freeze(state)
```

```ts
const defaultTheme = {
  backgroundColor: "orange" as "orange",
  borderColor: "red" as "red"
}
```

```ts
type User = {
  name: string
  [k: string]: any
}


type User = {
  name: string
  [k: string]: number | string
}
```

```ts
type Answer = 'mighty' | 'lot' | 'few' | 'entirely'

type User = {
  name: string
  enquete: { [k: string]: Answer | undefined }
}
```

```ts
type Question = 'exercise_habits' | 'time_of_sleeping'
type Answer = 'mighty' | 'lot' | 'few' | 'entirely'
type User = {
  name: string
  enquete: { [k in Question]?: Answer }
}


"compilerOptions.noImplicitAny": true
"compilerOptions.strict": true
```

```ts
interface Functions {
  [k: string]: Function
}


interface ReturnPromises {
  [k: string]: () => Promise<any>
}
```

```ts
const tuple2 = [false, 1, '2'] as const // readonly


const A = 'A' as const // const A: 'A'
let B = A // let B: 'A'


function decrement() {
  return { type: 'DECREMENT' } as const // readonly
}


export default {
  increment: 'INCREMENT',
} as const


import constants from './constants'
const n = constants // readonly
```

```ts
if (typeof value === 'foo')


if ('bar' in user)


if (baz instanceof Animal)


switch(user.gender)
  case 'male'
```

```ts
function isUserA(user: UserA | UserB): user is UserA {
  return user.name !== undefined
}


function filterUser(user: UserA | UserB): user is UserB {
  return 'graduate' in user
}

const filteredUsers = users.filter(filterUser)

const filteredUsers: UserB[]
```

```ts
let o1 = { p1: 'test' }
let o2 = { p1: 'test', p2: 0 }
o1 = o2 // OK
o2 = o1 // Error :(


let o1 = {}
let o2 = { p1: 'test' }
```

```ts
let fn1 = (a: number) => 0
let fn2 = (b: number, s: string) => 0
fn2 = fn1 // OK
fn1 = fn2 // Error :(
```

```ts
class Animal
class Human

let animal: Animal = new Animal()
let human: Human = new Human()

animal = human // OK
human = animal // Error :(
```