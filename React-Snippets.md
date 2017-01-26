### React: empty import - `_i`
```
import ${1} from '${2}';
```

### React: import React - `_ir`
```
import React from 'react';
```

### React: import ReactDOM - `_ird`
```
import ReactDOM from 'react-dom';
```

### React: componentDidMount() { ... } - `_cdm`
```
componentDidMount() {
  
}
```

### React: componentDidUpdate(pp, ps) { ... } - `_cdup`
```
componentDidUpdate(prevProps, prevState) {
  
}
```

### React: componentWillMount() { ... } - `_cwm`
```
componentWillMount() {
  
}
```

### React: componentWillReceiveProps(np) { ... } - `_cwr`
```
componentWillReceiveProps(nextProps) {
  
}
```

### React: componentWillUnmount() { ... } - `_cwun`
```
componentWillUnmount() {
  
}
```

### React: componentWillUpdate(np, ns) { ... } - `_cwu`
```
componentWillUpdate(nextProps, nextState) {
  
}
```

### React: cx({ ... }) - `_cx`
```
cx({
  : 
});
```

### React: forceUpdate(...) - `_fup`
```
forceUpdate(callback);
```

### React: getDefaultProps() { return {...} } - `_gdp`
```
getDefaultProps() {
  return {
    
  };
},
```

### React: getInitialState() { return {...} } - `_gis`
```
getInitialState() {
  return {
    : 
  };
},
```

### React: isMounted() - `_ism`
```
isMounted()
```

### React: Class.propTypes = { ... } - `_cpt`
```
.PropTypes = {
  : React.PropTypes.string
}},
```

### React: propTypes { ... } - `_pt`
```
propTypes: {
  : React.PropTypes.string
},
```

### React: React.PropTypes. - `_rpt`
```
React.PropTypes.
```

### React: class skeleton - `_cer`
```
'use strict';
import React from 'react';

class  extends React.Component {

  render() {
    return (
      <div />
    );
  }

}

export default ;
```

### React: createClass skeleton - `_rcc`
```
'use strict';
import React from 'react';

export default React.createClass({

  render() {
    return (
      <div />
    );
  }

});
```

### React: render() { return ... } - `_ren`
```
render() {
  return (
    <div />
  );
}
```

### React: setState({ ... }) - `_sst`
```
this.setState({
  : 
});
```

### React: shouldComponentUpdate(np, ns) { ... } - `_scu`
```
shouldComponentUpdate(nextProps, nextState) {
  
}
```

### React: this.props. - `_props`
```
this.props.
```

### React: this.state. - `_state`
```
this.state.
```

### React: render(component, container, [callback]) - `_rrc`
```
React.render(< />, document.body, callback);
```

### React: constructor(props) - `_cns`
```
constructor(props) {
  super(props);
  this.state = ;
}
```

### React: class Foo extends Bar - `_clss`
```
class Foo extends React.Component {
  render() {
    
  }
}
```

### React: dangerouslySetInnerHTML - `_dnghtml `
```
dangerouslySetInnerHTML={{__html: ${1}}}
```