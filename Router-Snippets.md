### Router: router skeleton - `_rr`
```
'use strict';
import React from 'react';
import Router from 'react-router';
let { Route, DefaultRoute, NotFoundRoute } = Router;

// -- Import components
import App from '';

export default (
  <Route handler={App} path='/'>
    
  </Route>
);
```

### Router: Router.run( ... ) - `_run`
```
Router.run(routes, Router.HistoryLocaion, (Handler) => {
  React.render(<Handler />, document.getElementById('app'));
});
```

### Router: Router.create({ ... }) - `_rc`
```
var router = Router.create({
  routes: routes,
  location: Router.HistoryLocatio
});
router.run((Handler) => {
  React.render(<Handler />, document.getElementById('app'));
});
```

### Router: <Route /> - `_rt`
```
<Route name='' handler={} path='' />
```

### Router: Nested <Route></Route> - `_nrt`
```
<Route name='' handler={} path=''>
  
</Route>
```

### Router: <Redirect /> - `_rrt`
```
<Redirect from='' to= />
```

### Router: <NotFoundRoute /> - `_nfrt`
```
<NotFoundRoute handler={}/>
```

### Router: <DefaultRoute /> - `_drt`
```
<DefaultRoute handler={} />
```

### Router: <Link /> - `_ln`
```
<Link to='' params={} query={}></Link>
```

### Router: willTransitionTo(t, p) { ... } - `_wtt`
```
willTransitionTo(transition, params) {
  
},
```

### Router: willTransitionFrom(t, c) { ... } - `_wtf`
```
willTransitionFrom(transition, component) {
  
},
```

### Router: transition.abort() - `_ta`
```
transition.abort();
```

### Router: transition.retry() - `_tr`
```
transition.retry();
```

### Router: transition.redirect() - `_trd`
```
transition.redirect(to, params, query);
```