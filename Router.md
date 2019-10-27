# yarn add react-router-dom

# Route

```
<BrouserRouter>
<Route path="/" exact component={ Home } />
<Route path="/about" exact component={ About } />
<Route path="/user/:id" exact component={ User } />
```

```
function User({ match }) {
  return <h1>ID: { match.params.id }</h1>
}
```

# NavLink

```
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

```
<Route
  path="/user/:id" exact
  render={({ match }) => {
    return loggedIn ? (
      <h1>{ match.params.id }</h1>
    ) : (
      <Render to="/" />
    )
  }}
/>
```







