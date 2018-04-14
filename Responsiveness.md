> Responsiveness can be disabled [(?)](https://github.com/esr360/Kayzen-GS/wiki/Configuration#responsive)

Kayzen-GS columns are responsive out the box - the following breakpoint values have been defined to customize your layout - these values are completely flexible and customizable (see [Configuration](https://github.com/esr360/Kayzen-GS/wiki/Configuration) section):

* break-0: 0px,
* break-1: 460px,
* break-2: 720px,
* break-3: 940px,
* break-4: 1200px

By default, the columns will vertically stack on top of each other when the screen size is **less** than **940px** (break-3).

Sometimes you may want different columns to stack at different widths. To override the base value at which columns normally stack, you can add a special **helper class** to your row:

```html
<div class="row stack-break-2">                    
    <div class="span-3">Sidebar</div>
    <div class="span-9">Article</div>
</div>
```

[View Demo](http://esr360.github.io/Kayzen-GS/#responsiveness)

Using the `stack-break-2` class, the above columns will now stack on top of each other when the screen size is **less** than **720px** (break-2).

### Disable Column Stacking

To cause the columns to not stack at all, you can use either the `stack-break-0` helper class on your **row**:

```html
<div class="row stack-break-0">                    
    ...
</div>
```

To change the width of a single column manually at specific breakpoints, see [Adaptive Columns](https://github.com/esr360/Kayzen-GS/wiki/Adaptive-Columns).