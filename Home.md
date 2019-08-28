`@yuigoto/ctrl`
===============

> Generic, multi-purpose control class, mostly useful for html inputs.

Provides classes to manage single controls, control collections and, also, handle rendering of HTML inputs.

Contains an example component renderer for Bootstrap 4, with a React target.

Using
-----

Install it through `npm` with:

```
npm install --save @yuigoto/ctrl
```

Then import any of the classes on your project like:

```js
import { Ctrl, CtrlCollection, CtrlType, CtrlStates }  from "@yuigoto/ctrl";

let control = new Ctrl(),
    collection = new CtrlCollection();

control.type = CtrlType.DEFAULT;
control.state = CtrlStates.NORMAL;

collection.add(control);

...
```
