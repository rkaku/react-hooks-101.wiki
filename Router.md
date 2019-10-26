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

# Link

```
<BrouserRouter>
<NavLink
  className="App-link"
  to="/" exact
  activeStyle={{ color: "green" }}
>
  Home
</NavLink>
```









