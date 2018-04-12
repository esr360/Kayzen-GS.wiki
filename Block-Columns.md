Block Columns have no gutter (so the columns sit flush with each other) and are of equal height. To create a row of Block Columns, use the `row-block` class for your **row**:

```html	
<div class="row-block">
    ...
</div>
```

Block columns will naturally assume an equal width to each other if the naked `span` class is used for your column (as opposed to, say, `span-3`).

[View Demo](http://esr360.github.io/Kayzen-GS/#block-columns)

As with normal columns you can add helper classes to your row of block columns:

```html
<div class="row-block stack-break-2">                    
    ...
</div>
```