Start out with the input element you want to enable the Rangeable on:

```html
<input type="range" min="0" max="100" step="1">
```

Now create a new instance:

```javascript
const rangeable = new Rangeable(input, options);
```

You can pass either a reference to the input or a CSS3 selector string:

```javascript
const myRangeInput = document.getElementById('myRangeInput');
const rangeable = new Rangeable(myRangeInput);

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