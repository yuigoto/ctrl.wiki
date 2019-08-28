### Class: `Ctrl`

Multi-purpose control class, mostly useful for HTML inputs.

##### `new Ctrl(props)`

- `props` _`<Object>`_ Object containing parameters to define the control type, label, default value and other information like validation messages

#### Properties

###### **`name`** _`<String>`_
Control name, usually the input name.

###### **`label`** _`<String>`_
Control label, must be a human-readable string.

###### **`value`** _`<Any>`_
Holds the current value, can be used to set the default value.

###### **`disabled`** _`<Boolean>`_
If the current controller is disabled or not.

###### **`options`** _`<Array>`_
Holds the control options when using one of these types:
- `CtrlType.SINGLE_OPTION`
- `CtrlType.MULTIPLE_OPTION`
- `CtrlType.DROPDOWN`

###### **`state`** _`<Number>`_
Control state, based on `CtrlStates`.

###### **`placeholder`** _`<String>`_
Human-readable placeholder text, for input fields.

###### **`type`** _`<Number>`_
Control type, determines how the control behaves and works. See `CtrlType`.

###### **`custom`** _`<Boolean>`_
Custom flag, should be deprecated in the near future, as it's basically for use with the Bootstrap 4 Renderer, as of now.

###### **`customClass`** _`<String>`_
Custom CSS class to be applied on the input (or anything else the renderer uses).

###### **`onChange`** _`<Function>`_
`onChange` event callable, must be a function that accepts the control value as parameter.

Example:
```js
(value) => {
  // Do something here
}
```

###### **`interceptor`** _`<Array|Function>`_
Callable or array of callable functions that are applied on the control's value during validation/processing.

They should accept the value provided and return the parsed/modified value, and are executed on a first come/first served basis, passing the result on to the next one on the queue.

Example:
```js
(value) => {
  // Do something here
  return modifiedValue;
}
```

###### **`interceptors`** _`<Array|Function>`_
Alias for `interceptor`.

###### **`message`** _`<String>`_
Stores the current control message to be displayed. Usually stores status messages.

###### **`required`** _`<Boolean>`_
If the controller is required or not.

###### **`requiredMessage`** _`<String>`_
Required status message.

###### **`maxLength`** _`<Number>`_
Max input length (for text inputs).

###### **`maxLengthMessage`** _`<String>`_
Max input length error message.

###### **`minLength`** _`<Number>`_
Min input length (for text inputs).

###### **`minLengthMessage`** _`<String>`_
Min input length error message.

###### **`maxAnswers`** _`<Number>`_
Max answers allowed, when using controls like `CtrlType.MULTIPLE_OPTION`.

###### **`maxAnswersMessage`** _`<String>`_
Max answers validation message.

###### **`minAnswers`** _`<Number>`_
Min answers allowed, when using controls like `CtrlType.MULTIPLE_OPTION`.

###### **`minAnswersMessage`** _`<String>`_
Min answers validation message.

###### **`regex`** _`<RegExp>`_
Regular expression used to validate the input.

###### **`regexMessage`** _`<String>`_
Regular expression validation message.

###### **`cnpjMessage`** _`<String>`_
Validation message used in `CtrlType.CNPJ` (Brazilian Legal Entity Document) inputs.

###### **`cpfMessage`** _`<String>`_
Validation message used in `CtrlType.CPF` (Brazilian Natural Person Registry) inputs.

###### **`pisMessage`** _`<String>`_
Validation message used in `CtrlType.PIS` (Brazilian Social Integration Program) inputs.

###### **`creditCardMessage`** _`<String>`_
Validation message used with `CtrlType.CREDIT_CARD` inputs.

###### **`emailMessage`** _`<String>`_
E-mail validation message.

###### **`urlMessage`** _`<String>`_
URL validation message.

###### **`cols`** _`<Number>`_
`CtrlType.TEXTAREA` type input column limit.

###### **`rows`** _`<Number>`_
`CtrlType.TEXTAREA` type input row limit.

-----

#### Public Methods

##### `getType()`

Returns the controller type, for you to used as the `type` attribute on input tags ("text", "radio", etc.).

- **Returns**: _`<String>`_

##### `isValueSelected()`

Checks if the desired option is currently selected/present on the value array.

Works only for multi-option type inputs.

_Must be fired on the renderer._

- `option` _`<Any>`_ Option to test
- **Returns**: _`<Boolean>`_

##### `onBooleanChange()`

Fires when a boolean type input suffers change/toggle.

_Must be fired on the renderer._

- `value` _`<Boolean>`_ Current control value

##### `onValueChange()`

Fires when the value is modified.

_Must be fired on the renderer._

- `value` _`<Any>`_ Value to update

##### `onValueToggle()`

Fires when a single option is checked/unchecked on a multi-option input type.

Must be executed individually on each check.

_Must be fired on the renderer._

- `value` _`<Type>`_ Value to toggle

##### `resetState()`

Resets control state to default.

##### `applyInterceptors()`

Applies any interceptor declared for the current control on its value.

- `value` _`<Any>`_ Value to be intercepted
- **Returns**: _`<Any>`_

##### `invalidate()`

Invalidates this control with an error message, may be used to force invalidation or override the current message.

- `message` _`<String>`_ New validation message 
- **Returns**: _`<Ctrl>`_

##### `sanitizeToNumbersOnly()`

Removes non-digit characters from a string.

> **IMPORTANT:**
> Might break float values!

- `value` _`<String|Number>`_ Value to be sanitized
- **Returns**: _`<String>`_

##### `validate()`

Validates the control.

- **Returns**: _`<Boolean>`_

##### `toString()`

Overrides the default `toString()` method.

- **Returns**: _`<String>`_

##### `toJSON()`

Overrides the default `toJSON()` method, returns a single object with key/value pairs of the control's names and values.

Not all values are returned, only the presentation-related ones.

- **Returns**: _`<Object>`_
