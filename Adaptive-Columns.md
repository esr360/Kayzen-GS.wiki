Adaptive Columns allow for more flexibility - they allow you to specify a custom width for each breakpoint value using the [fraction](#fractions) values from the configurtion:
	
```html		
<div class="row-flow">                    
    <div class="span-3 break-3-third break-2-half break-1-full">...</div>
    <div class="span-3 break-3-third break-2-half break-1-full">...</div>
    <div class="span-3 break-3-third break-2-half break-1-full">...</div>
    <div class="span-3 break-3-third break-2-half break-1-full">...</div>
    <div class="span-3 break-3-third break-2-half break-1-full">...</div>
    <div class="span-3 break-3-third break-2-half break-1-full">...</div>
</div> 
```

> Ensure you are using the `row-flow` class on your row when using adaptive columns

If `mobile-first` is enabled (by default it is *disabled*), instead your code would look somthing like:

```html	
<div class="row-flow">                    
    <div class="span break-1-half break-2-third break-3-quarter">...</div>
    <div class="span break-1-half break-2-third break-3-quarter">...</div>
    <div class="span break-1-half break-2-third break-3-quarter">...</div>
    <div class="span break-1-half break-2-third break-3-quarter">...</div>
    <div class="span break-1-half break-2-third break-3-quarter">...</div>
    <div class="span break-1-half break-2-third break-3-quarter">...</div>
</div> 
```

[View Demo](http://esr360.github.io/Kayzen-GS/#adaptive-columns) | [Learn More](#mobile-first)