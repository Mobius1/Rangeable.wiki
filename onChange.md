### Type: `Function`
#### Default `undefined`

Define a callback to be called on value change.

The callback has one argument which is the current value(s) of the input. The callback fires whenever the value changes, including during `mousemove/touchmove`.

```javascript
const rangeable = new Rangeable(input, {
    onChange: function(value) {
        // do something on value change
    }
});
```