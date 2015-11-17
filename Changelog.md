## v0.3.0
Adding four new snippets
`React: constructor(props)`
`React: class Foo extends Bar`
`React: Class.propTypes = { ... }`
`React: class skeleton`

also refactored the lifecycle functions to default to ES2015 class syntax an example would be
```
componentWillMount() {

}
```
notice there isn't a trailing comma the first tab stop is in the function and the second tab stop is after the ending brace. If you are using `createClass` still then you'll need to tab twice add the semi and shift tab once to get back into the function. If there are many who are affected by this please start a [discussion](https://github.com/webbushka/atom-react-snippets/issues).