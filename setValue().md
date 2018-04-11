Set the value of the instance.

Just pass a `Number` as the first parameter to set the range to the value you want.

```javascript
// Set the value to 25
rangeable.setValue(25);
```

If the instance is using the `multiple` option, you can tell the it which value to set by passing the `index` as the second parameter:

```javascript
// Set the first value to 12
rangeable.setValue(12, 0);

// Set the second value to 64
rangeable.setValue(64, 1);
```
