## v0.3.0
Adding four new React snippets  
[React: constructor(props)](https://github.com/webbushka/atom-react-snippets/wiki/React-Snippets#react-constructorprops---_cns)  
[React: class Foo extends Bar](https://github.com/webbushka/atom-react-snippets/wiki/React-Snippets#react-class-foo-extends-bar---_clss)  
[React: Class.propTypes = { ... }](https://github.com/webbushka/atom-react-snippets/wiki/React-Snippets#react-classproptypes-------_cpt)  
[React: class skeleton](https://github.com/webbushka/atom-react-snippets/wiki/React-Snippets#react-class-skeleton---_cer)  

Updated [Flux AppDispatcher](https://github.com/webbushka/atom-react-snippets/wiki/Flux-Snippets#flux-appdispatcher---_fad) key to be `_fad` instead of `fd`

also refactored the lifecycle functions to default to ES2015 class syntax an example would be
```
componentWillMount() {

}
```
notice there isn't a trailing comma the first tab stop is in the function and the second tab stop is after the ending brace. If you are using `createClass` still then you'll need to tab twice add the semi and shift tab once to get back into the function. If there are many who are affected by this please start a [discussion](https://github.com/webbushka/atom-react-snippets/issues).