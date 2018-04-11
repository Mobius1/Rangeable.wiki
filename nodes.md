## Type: `Array`

Returns an array of nodes used to render the instance.

* `container` - The main container element.
* `track` - The track that container that the handles and bar slide in.
* `handle` - The handle element(s). Will be an `Array` for `double` sliders.
* `progress` - The progress bar.
* `tooltip` - The tooltip. Will be an `Array` for `double` sliders.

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