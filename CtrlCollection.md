### Class: `CtrlCollection`

Provides an easy way to manage groups of `Ctrl` instances for forms or other uses.

##### `new CtrlCollection()`

No parameters are required to start a collection .

#### Properties

###### **`controls`** _`<Array<Ctrl>>`_
Stores all control objects available on the current collection.

#### Public Methods

##### `add(controlArgs)`

Adds a `Ctrl` instance to the collection or creates a new one if providing only an object with the properties for the controller.

- `controlArgs` _`<Ctrl|Object>`_ `Ctrl` instance or object with properties to instantiate one
- **Returns**: _`<CtrlCollection>`_

##### `get(name)`

Retrieves a control from the collection, returns `false` if no controller is found.

- `name` _`<String>`_ Control `name` property
- **Returns**: _`<Ctrl|Boolean>`_

##### `getValue(name)`

Retrieves a control's value from the collection, returns `undefined` if no controller is found.

- `name` _`<String>`_ Control `name` property
- **Returns**: _`<Any|Boolean>`_

##### `set(control)`

Defines/updates/changes a control in the collection, just provide a valid `Ctrl` instance and the method does the merging/overriding or setting.

- `control` _`<Ctrl>`_ Control to add/update
- **Returns**: _`<CtrlCollection>`_

##### `setValue(name, value)`

Sets the value only for a single control.

- `name` _`<String>`_ Control name
- `value` _`<Any>`_ Value to be set
- **Returns**: _`<CtrlCollection>`_

##### `remove(name)`

Removes a control from the collection.

- `name` _`<String>`_ Control name
- **Returns**: _`<CtrlCollection>`_

##### `validate()`

Validates the collection, executing `[Ctrl].validate()` on each controller.

- **Returns**: _`<Boolean>`_

##### `invalidate(name, message)`

Forces invalidation on a single control in the collection, providing a specific message.

- `name` _`<String>`_ Control name
- `message` _`<String>`_ New message to be set
- **Returns**: _`<CtrlCollection>`_

##### `invalidateAll()`

Forces invalidation on **ALL** controls, USE WITH CARE!

- **Returns**: _`<CtrlCollection>`_

##### `toString()`

Overrides the default `toString()` method.

- **Returns**: _`<String>`_

##### `toJSON()`

Overrides the default `toJSON()` method, returns a single object with key/value pairs of the control's names and values.

Not all values are returned, only the presentation-related ones.

- **Returns**: _`<Object>`_

##### `toObject()`

Alias for `toJSON()`

- **Returns**: _`<Object>`_
