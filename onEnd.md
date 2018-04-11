### Type: `Function`
#### Default `undefined`

Define a callback to be called on `mouseup/touchend`.

The callback has one argument which is the current value(s) of the input.

```javascript
const rangeable = new Rangeable(input, {
    onEnd: function(value) {
        // do something on value change
    }
});
```