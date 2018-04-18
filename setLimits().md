Quickly sets the limits for the handles.

The instance will automatically set the value to within the limits should the current one be outside of them.

# [Live Demo](https://codepen.io/Mobius1/pen/vRoMpV?editors=0010)

### Single
Pass an object with the `min` and/or `max` properties to set the limits for the handle.
```javascript
slider.setLimits({
    min: 10,
    max: 90
});
```

### Double
Pass an array of objects (one for each handle) with the `min` and/or `max` properties to set the limits for the handle.
```javascript
slider.setLimits([
    {
        min: 10,
        max: 40
    }, {
        min: 60,
        max: 90
    },
]);
```

# [Live Demo](https://codepen.io/Mobius1/pen/vRoMpV?editors=0010)