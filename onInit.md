## Type: 'Function`
### Default `undefined`

Define a callback to be called when the instance has fully loaded / rendered.

```javascript
const rangeable = new Rangeable(input, {
    onInit: function(value) {
        // do something when the instance has loaded
    }
});
```