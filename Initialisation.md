Start out with the input element you want to enable the Rangeable on:

```html
<input type="range" id="myRangeInput">
```

Now create a new instance. You can pass either a reference to the input or a CSS3 selector string:

```javascript
const input = document.getElementById('myRangeInput');
const rangeable = new Rangeable(input);

// or

const rangeable = new Rangeable('#myRangeInput');
```

You can also pass a object as the second parameter to adjust the options:

```javascript
const rangeable = new Rangeable('#myRangeInput', {
    multiple: true,
    values: [10, 45],
    ...
});
```

You can also access the instance via the `rangeable` property attached to the input.

## Accessability

Whether the instance is a `single` or `double` slider, you can tab to the handles and control them with the arrow keys as you would with a native range slider.