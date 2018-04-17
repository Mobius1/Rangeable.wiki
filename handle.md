### Type: `Object`

Single sliders only. See the [`handles`](https://github.com/Mobius1/Rangeable/wiki/handles) property for use on double sliders.

The `min` and `min` values can also be set dynamically with the [`setLimits()`](https://github.com/Mobius1/Rangeable/wiki/setLimits()) method.

```javascript
handle: {
    min: Number,
    max: Number,
    locked: Boolean
}
```

# [Live Demo](https://codepen.io/Mobius1/pen/wmVZPV?editors=0010)

Set a variety of options for the handle on single sliders.

### `min`
##### Type: `Number`

Set the minimum value the handle can move to.

### `max`
##### Type: `Number`

Set the maximum value the handle can move to.

### `locked`
##### Type: `Boolean`

Set to `true` to lock the handle and prevent movement with mouse/touch controls.

## Example 1

Create a slider with a range of `0` to `100`, but limit the handle to `10` and `80`:
```javascript
const slider = new Rangeable(myInput, {
    min: 0,
    max: 100,
    handle: {
        min: 10
        max: 80,
    }
});
```

## Example 2

Lock the handle to prevent movement:
```javascript
const slider = new Rangeable(myInput, {
    handle: {
        locked: true
    }
});
```

# [Live Demo](https://codepen.io/Mobius1/pen/wmVZPV?editors=0010)