### Flux Action - `_fa`
```
'use strict';
import AppDispatcher from '../dispatcher/AppDispatcher';
import constants from '../constants/constants';
import utils from '../utils/utils;'

export default {
  
};
```

### Flux: AppDispatcher - `_fad`
```
'use strict';
import { Dispatcher } from 'flux';

let AppDispatcher = new Dispatcher();

AppDispatcher.handleAction = function(action) {
	this.dispatch({
		source: 'VIEW_ACTION',
		action: action
	});};

export default AppDispatcher;
```

### Flux: Store - `_fs`
```
'use strict';
import AppDispatcher from '../dispatcher/AppDispatcher';
import appConstants from '../constants/appConstants';
import { EventEmitter } from 'event';
import assign from 'react/lib/Object.assign';

let _state = {};

let store = assign({}, EventEmitter.prototype, {
  
});

AppDispatcher.register((payload) => {
  let { action } = payload;

   switch(action.actionType) {

    default:
      return true;
  }
});

export default store;
```