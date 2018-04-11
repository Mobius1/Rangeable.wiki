Set the value of the instance.

Just pass a `Number` as the first parameter to set the range to the value you want.

```javascript
// Set the value to 25
rangeable.setValue(25);
```

If using `multiple` option, you can tell the instance which value to set be passing the `index` as the second parameter:


```javascript
// Set the first value to 12
rangeable.setValue(12, 0);

// Set the second value to 64
rangeable.setValue(64, 1);
```
