- pages
- actions
- types
  - creatorsToActions
- components
- hooks

# Props

```jsx
import PropTypes from 'prop-types'

function MyComp({ str, onClick, obj }) {
  return <div onClick={ onClick }>{ str }</div>
}

MyComp.propTypes = {
  str:PropTypes.string,
  onClick:PropTypes.func.isRequired
  onj:PropTypes.shape({
    name:PropTypes.string,
    age:PropTypes.number,
    gender:PropTypes.oneOf(['M', 'F']),
    birthdate:PropTypes.instanceOf(Date)
  })
}
```

```jsx
function onClickHandle() {
}

<MyComp 
  str="Hi"
  onClick={ onClickHandle }
  obj={ { name: "John" } }
></MyComp>
```

# Flow

### yarn add -D flow-bin

```json
"scripts": {
  "flow": "flow"
},
```

### npm run flow init

```jsx
import * as React from 'react'

type MyCompProps = {
  name:string,
  age?:Number,
  children:React.Node
}
```

# TypeScript

### create-react-app hogehoge --typescript

```tsx
interface MyCompInterface {
  name: string
}

type MyCompType = {
  name: string,
  gender: "M" | "F",
  isMarried?: boolean,
  [key: string]: any
}

function MyComp({ name, gender, whatever }: MyCompType) {
  return <div>{ name } : { gender } : { whatever }</div>
}
```

```tsx
<MyComp
  name="John"
  gender="M"
  whatever="true"
/>
```









