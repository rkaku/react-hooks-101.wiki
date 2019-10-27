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

```jsx

```

# TypeScript

```tsx

```