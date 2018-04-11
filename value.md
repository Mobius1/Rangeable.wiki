#### Type: `Mixed`
#### Default: Single: `50`, Double: `[input.min, input.max]`

## Single
Sets the initial value. If no value is passed, the input element's value property will be used. If both are undefined, the value will be set to the halfway point between the `min` and `max` values.

## Multiple
When using the `multiple` option, you need to pass two values as an array:

```javascript
// set the first handle at 10 and the second handle to 80
new Rangeable(input, {
    multiple: true,
    value: [10, 80]
});
```