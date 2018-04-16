### Type: `Object`

Set a variety of options for the handle on single sliders.

### `min`

Set the minimum value the handle can move to.

### `max`

Set the maximum value the handle can move to.

### `locked`

Set to `true` to lock the handle and prevent movement with mouse/touch controls.

## Example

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