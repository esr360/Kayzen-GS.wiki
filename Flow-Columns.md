Flow Columns are more flexible than regular columns - each visual row of columns does not need to be wrapped in its own **row** container - all your columns for all your rows can be placed in just one main **row** parent element with the `row-flow` class:

```html
<div class="row-flow">
    <div class="span-6">...</div>
    <div class="span-6">...</div>
    <div class="span-4">...</div>
    <div class="span-4">...</div>
    <div class="span-4">...</div>
    <div class="span-3">...</div>
    <div class="span-3">...</div>
    <div class="span-3">...</div>
    <div class="span-3">...</div>
</div>
```

[View Demo](http://esr360.github.io/Kayzen-GS/#flow-columns)

The above code will produce something similiar the following:

```html
<div class="row">
    <div class="span-6">...</div>
    <div class="span-6">...</div>
</div>
<div class="row">
    <div class="span-4">...</div>
    <div class="span-4">...</div>
    <div class="span-4">...</div>
</div>
<div class="row">
    <div class="span-3">...</div>
    <div class="span-3">...</div>
    <div class="span-3">...</div>
    <div class="span-3">...</div>
</div>
```

As with normal columns you can add helper classes to your row of flow columns:

```html
<div class="row-flow stack-break-2">                    
    ...
</div>
```