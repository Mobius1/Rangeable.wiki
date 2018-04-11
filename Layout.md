When fully rendered, the instance will be laid out in the following ways:

## Single Layout
```html
<div class="ranger-container has-tooltip show-tooltip"> <!-- CONTAINER -->
    <input class="ranger-input" type="range"> <!-- INPUT -->
    <div class="ranger-track"> <!-- TRACK -->
        <div class="ranger-progress"> <!-- PROGRESS -->
            <div class="ranger-handle"> <!-- HANDLE -->
                <div class="ranger-tooltip"></div> <!-- TOOLTIP -->
            </div>
        </div>
    </div>
</div>
```

## Double Layout
```html
<div class="ranger-container has-tooltip show-tooltip"> <!-- CONTAINER -->
    <input class="ranger-input" type="range"> <!-- INPUT -->
    <div class="ranger-track"> <!-- TRACK -->
        <div class="ranger-progress"> <!-- PROGRESS -->
            <div class="ranger-handle"> <!-- HANDLE 1 -->
                <div class="ranger-tooltip"></div> <!-- TOOLTIP 1 -->
            </div>
            <div class="ranger-handle"> <!-- HANDLE 2 -->
                <div class="ranger-tooltip"></div> <!-- TOOLTIP 2 -->
            </div>
            <div class="ranger-tooltip"></div> <!-- TOOLTIP 3 -->
        </div>
    </div>
</div>
```

The extra tooltip in the `double` layout is used to display the values when the two single tooltips collide.

If required, you can grab a reference to these nodes quickly by [utilising the `nodes` property](https://github.com/Mobius1/Rangeable/wiki/nodes).