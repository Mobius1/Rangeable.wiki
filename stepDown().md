Decreases the value of the slider by it's defined `step` property.

```javascript
slider.stepDown();
```

When using double sliders, just pass the index of the slider as the first parameter:

```javascript
// decrease the first handle's value
slider.stepDown(0);

// decrease the second handle's value
slider.stepDown(1);
```