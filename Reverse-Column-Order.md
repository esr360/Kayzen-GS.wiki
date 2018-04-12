To reverse the order of all columns in a given row, the `row-reverse` helper class is used:

```html
<div class="row row-reverse">
    ...
</div>
```

> This helper class will work with all column types.

[View Demo](http://esr360.github.io/Kayzen-GS/#reverse-column-order)

When columns become stacked, the left one becomes the top and the right one becomes the bottom. Sometimes you way wish to reverse this behaviour. To conditionally reverse the columns at a given breakpoint, you can use a seperate helper class of `reverse-break-3`, adding the appropriate breakpoint value as desired:

```html
<div class="row reverse-break-3">
    ...
</div>
```