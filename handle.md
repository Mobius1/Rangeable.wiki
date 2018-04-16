### Type: `Object`

Set a variety of options for the handle on single sliders.

### `min`

Set the minimum value the handle can move to.

### `max`

Set the maximum value the handle can move to.

### `locked`

Set to `true` to lock the handle and prevent movement with mouse/touch controls.

```javascript
const slider = new Rangeable(myInput, {
    handle: {
        min: 10
        max: 80,
        locked: false
    }
});
```