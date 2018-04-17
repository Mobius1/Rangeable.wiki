### Type 'Array'

Double sliders only. See the [`handle`](https://github.com/Mobius1/Rangeable/wiki/handle) property for use on single sliders.

Same setup for the [`handle`](https://github.com/Mobius1/Rangeable/wiki/handle) property, but instead of passing an object, you must pass an `array` of objects - one for each handle.

The `min` and `min` values can also be set dynamically with the [`setLimits()`](https://github.com/Mobius1/Rangeable/wiki/setLimits()) method.

```javascript
const slider = new Rangeable(myInput, {
    min: 0,
    max: 100,
    handles: [{
        min: 10,
        max: 30,
    }, {
        min: 70
        max: 90,
    }]
});
```

# [Live Demo](https://codepen.io/Mobius1/pen/vRoMpV?editors=0010)