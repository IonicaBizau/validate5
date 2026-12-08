## Documentation

You can see below the API reference of this module.

### `validate5(forms)` <sup><small><kbd>function</kbd></small></sup>

Handles the submit event on the selected forms.

You may want to extend the `validate5.patterns` object with custom types. By default it has validation for:

 - `email`: `[emailRegex, "Invalid email address"]`

e.g. `validate5.patterns.myCustomType = [/^[0-9]+$/g, "Not a number."]`

Use the `validate5.skips` array to handle elements that should be skipped when validating. By default it skips the `type=submit` inputs.

e.g.

```js
validate5.skips.push(function (c) {
  if (c.getattribute("data-ignore-validation")) { return true; }
});
```

#### Params
- **String** `forms`: The form(s) selector you want to automagically validate on submit.

### `validateInput(input)` <sup><small><kbd>function</kbd></small></sup>

Validates an input element.

#### Params
- **HTMLElement** `input`: The input to validate.

#### Return
- **Validify** The [`validify`](https://github.com/IonicaBizau/validify) result.

### `radioGroup(input)` <sup><small><kbd>function</kbd></small></sup>

Gets the radio buttons belonging to the same group as the provided one.

#### Params
- **HTMLElement** `input`: The radio input element.

#### Return
- **Array** The radio inputs in the same group (same `name`, same form).

### `inputs(formElm, cb)` <sup><small><kbd>function</kbd></small></sup>

Iterate the inputs in the provided form.

#### Params
- **HTMLElement** `formElm`: The form element.
- **Function** `cb`: The callback function.

#### Return
- **Array** The array of inputs.

### `validateForm(formElm)` <sup><small><kbd>function</kbd></small></sup>

Validates the form element.

#### Params
- **HTMLElement** `formElm`: The form element.

#### Return
- **Array** An array of errors.

### `showErrors(formElm)` <sup><small><kbd>function</kbd></small></sup>

Validates the form and displays the errors.

#### Params
- **HTMLElement** `formElm`: The `<form>` element to validate.

#### Return
- **Array|Boolean** An array of errors or `false` if all the fields are valid.

