A `Rangeable` instance can be initialised with a number of custom options.

Just pass an `Object` to the `constructor` with your options:

```javascript
const rangeable = new Rangeable(input, {
    type: "single",
    tooltips: "always",
    min: 0,
    max: 100,
    step: 1,
    value: 50,
    vertical: false,
    controls: undefined,
    formalTooltip: text => text,
    onInit: function() {
        // do something when the instance has loaded
    },
    onStart: function() {
        // do something on mousedown/touchstart
    },
    onChange: function() {
        // do something when the value changes
    },
    onEnd: function() {
        // do something on mouseup/touchend
    }
});
```

---

## Options Reference
* [type](https://github.com/Mobius1/Rangeable/wiki/type)
* [min](https://github.com/Mobius1/Rangeable/wiki/min)
* [max](https://github.com/Mobius1/Rangeable/wiki/max)
* [step](https://github.com/Mobius1/Rangeable/wiki/step)
* [value](https://github.com/Mobius1/Rangeable/wiki/value)
* [vertical](https://github.com/Mobius1/Rangeable/wiki/vertical)
* [tooltips](https://github.com/Mobius1/Rangeable/wiki/tooltips)
* [controls](https://github.com/Mobius1/Rangeable/wiki/controls)
* [formalTooltip](https://github.com/Mobius1/Rangeable/wiki/formalTooltip)
* [onInit](https://github.com/Mobius1/Rangeable/wiki/onInit)
* [onStart](https://github.com/Mobius1/Rangeable/wiki/onStart)
* [onChange](https://github.com/Mobius1/Rangeable/wiki/onChange)
* [onEnd](https://github.com/Mobius1/Rangeable/wiki/onEnd)
* [updateThrottle](https://github.com/Mobius1/Rangeable/wiki/updateThrottle)