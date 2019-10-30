[react-router@v4を使ってみよう：シンプルなtutorial][0]

[0]: https://qiita.com/muijp/items/b4ca1773580317e7112e "https://qiita.com/muijp/items/b4ca1773580317e7112e"


# yarn add react-router-dom

# Route

```jsx
<BrouserRouter>
<Route path="/" exact component={ Home } />
<Route path="/about" exact component={ About } />
<Route path="/user/:id" exact component={ User } />
```

```jsx
function User({ match }) {
  return <h1>ID: { match.params.id }</h1>
}
```

# NavLink

```jsx
<BrouserRouter>
<NavLink
  className="App-link"
  to="/" exact
  activeClassName="Link-active-style"
>
  Home
</NavLink>
```

# Redirect

```jsx
<Route
  path="/user/:id" exact
  render={({ match }) => {
    return loggedIn ? (
      <h1>{ match.params.id }</h1>
      // <User match={ match } /> ??
    ) : (
      <Render to="/" />
    )
  }}
/>
```

# Prompt

```jsx
const [loggedIn, setLoggedIn] = useState(false)
const [name, setName] = useState("")

function onChangeHandle(event) {
  setName(event.target.value)
}
```

```jsx
<ul className="ul-style">
<li className="li-style">

<input
  type="text"
  value="name"
  onChange={ onChangeHandle }
/>

<Prompt
  when={ loggedIn && !name }
  message={(location) => {
    return location.pathname.startWith('/user') ? true : "Are you sure?"
  }}
/>
```

```scss
.ul-style {
  display: flex;
  flex-direction: row;
}

.li-style {
  width: 200px;
  list-style-type: none;
  border: 1px solid gray;
  padding: 5px;
}

.button {
  width: 100px;
  padding: 5px;
}
```




