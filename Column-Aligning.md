Whilst Kayzen-GS does not come with any classes or mixins to align your columns, it is extremely easy to add this functionality yourself. To **horizontally align** a row of columns, simply set the `text-align` CSS property of your row to either `left`, `right` or `center` as desired:

```html	
<div class="row" style="text-align: center">
    <div class="span-6">This column is centrally aligned.</div>
</div>
```

To **vertically align** your columns, set the `vertical-align` CSS property of your column. By default, this is set to `top`.

```html	
<div class="row" style="height: 200px">
    <div class="span-3" style="vertical-align: top">
        This column is top aligned.
    </div>
    <div class="span-3" style="vertical-align: middle">
        This column is middle aligned.
    </div>
    <div class="span-3" style="vertical-align: bottom">
        This column is bottom aligned.
    </div>
    <div class="span-3" style="vertical-align: middle; height: 200px">
            This column is middle aligned.
    </div>
</div>
```

[View Demo](http://esr360.github.io/Kayzen-GS/#column-aligning)