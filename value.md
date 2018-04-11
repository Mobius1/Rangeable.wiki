#### Type: `Mixed`

## Single

Sets the initial value. If no value is passed, the input element's value property will be used. If both are undefined, the value will be set to the halfway point between the `min` and `max` values.

## Multiple
When using the `multiple` option, you need to pass two values as an array.

Defaults to the `min` and `max` values.

```javascript
// set the first handle at 10 and the second handle to 80
new Rangeable(input, {
    multiple: true,
    value: [10, 80]
});
```