### Type: `Function`
#### Default `undefined`

Define a callback to customise the tooltip content.

The callback has one argument which is the current value(s) of the tooltip(s);

```javascript
const rangeable = new Rangeable(input, {
    formatTooltip: function(value) {
        return `${value}mm`;
    }
});
```