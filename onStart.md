### Type: `Function`
#### Default `undefined`

Define a callback to be called on `mousedown/touchstart`.

The callback has one argument which is the current value(s) of the input;

```javascript
const rangeable = new Rangeable(input, {
    onStart: function(value) {
        // do something on mousedown/touchstart
    }
});
```