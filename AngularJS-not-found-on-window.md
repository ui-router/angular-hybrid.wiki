If you get an error `AngularJS not found on window` you need to tell `ngUpgrade` how to access the `angular` variable via the `setAngularJSGlobal()` function.

For example:
```ts
import * as angular from 'angular';
import {setAngularJSGlobal} from '@angular/upgrade/static';
setAngularJSGlobal(angular);
```