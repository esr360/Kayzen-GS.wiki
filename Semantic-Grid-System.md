You can use Kayzen-GS to build your own grid system using semantic class names whilst retaining complete control over the flexibility of your columns.

[View Examples](http://esr360.github.io/Kayzen-GS/#semantic-examples)

#### Creating a Semantic Row

```scss
.main {
    @include row;
}
```

In the above example we are using **main** as our semantic class name.

**Creating a semantic row for Flow Columns:**


```scss
.portfolio-items {
    @include row('flow');
}
```

In the above example, our semantic class name for our row of Flow Columns is **portfolio-items**.

#### Creating a Semantic Column

##### Basic Example

```scss
.sidebar {
    @include column((
        'width' : (3, 12)
    ));
}
```

This will create a column that spans 3 out of 12 columns in width, so **1/4** or **25%**. Alternatively, you can achieve the same thing with this:

```scss
.sidebar {
    @include column((
        'width' : 'quarter'
    ));
}
```

> You can use any fractions defined in the [Configuration](#fractions).

Or even this:

```scss
.sidebar {
    @include column((
        'width' : 25%
    ));
}
```

Note that perhaps surprisingly the above examples do **not** produce a `width` value of **25%**, but rather a calculated value based off the value of the `gutter` value. This is so you can easily create columns without having to think about the effect of gutters like so:

```scss
.sidebar {
    @include column((
        'width' : 20%
    ));
}

.content {
    @include column(
        'width' : 70%
    ));
}

.promo {
    @include column(
        'width' : 10%
    ));
}
```

Which will produce the following CSS, assuming the default value of **2.5%** for your `gutter`:

```css
.sidebar {
    width: 18%;
    margin-left: 2.5%;
}

.content {
    width: 69.25%;
    margin-left: 2.5%;
}

.promo {
    width: 7.75%;
    margin-left: 2.5%;
}
```

Note that the **first-child** in a row of normal columns has its `margin-left` removed (this is *not* the case for [Flow Columns](#flow-columns-2)).

##### Column Types

All the column types from the default grid system are also available to use in your semantic grid system.

###### Flow Columns

> Ensure that your semantic row container is also set to `flow`.

```scss
.portfolio-item {
    @include column((
        'type'  : 'flow',
        'width' : (3, 12)
    ));
}
```

[View Demo](http://esr360.github.io/Kayzen-GS/#flow-columns-semantic)

###### Magic Columns

```scss
.portfolio-item {
    @include column(
        'type' : 'magic'
    );
} 
```

[View Demo](http://esr360.github.io/Kayzen-GS/#magic-columns-semantic)

###### Block Columns

```scss
.portfolio-item {
    @include column((
        'type'  : 'block',
        'width' : (3, 12)
    ));
}
```

[View Demo](http://esr360.github.io/Kayzen-GS/#block-columns-semantic)

###### No-Gutter Columns

```scss
.portfolio-item {
    @include column((
        'type'  : 'no-gutter',
        'width' : (3, 12)
    ));
}
```

[View Demo](http://esr360.github.io/Kayzen-GS/#no-gutter-columns-semantic)

##### Responsiveness

The default width for the stacking of semantic columns is set in the [Configuration](#options). You can override the default value like so:

```scss
.sidebar {
    @include column((
        'width' : 'quarter',
        'stack' : breakpoint('break-2')
    ));
}
```

This will cause the columns to stack when the screen size is less than **break-2** as opposed to the default value of **break-3**.

###### Adaptive Columns

When inside a Flow Columns container and with its `type` set to **flow**, you can set the width of your column at specific breakpoints using the **respond-to** option:

```scss
.portfolio-item {
    @include column((
        'type' : 'flow',
        'width': (3, 12),
        'respond-to' : (
            'break-3': (4, 12),
            'break-2': (6, 12),
            'break-1': (12, 12)
        )
    ));
}
```

[View Demo](http://esr360.github.io/Kayzen-GS/#semantic-adaptive)

With `mobile-first` enabled, a width is not required by default if you are using adaptive responsiveness - the column is 100% width up until **break-1** where it becomes 6/12's, then 4/12's at **break-2** and 3/12's at **break-3**.

```scss
.portfolio-item {
    @include column((
        'mobile-first': true: 
        'type': 'flow',
        'respond-to' : (
            'break-1': (6, 12),
            'break-2': (4, 12),
            'break-3': (3, 12)
        )
    ));
}
```

> You can set any fraction you want, for example you can write *(1, 2)* instead of *(6, 12)*.

You can also use numeric values for the width:

```scss
.portfolio-item {
    @include column((
        'type' : 'flow',
        'width': 25%,
        'respond-to' : (
            'break-3': 100/3,
            'break-2': 50%,
            'break-1': 100%
        )
    ));
}
```

Using the fractions from the [Configuration](#custom-configuration) you can substitue writing the fraction numbers for the fraction name like so:

```scss
.portfolio-item {
    @include column((
        'type' : 'flow',
        'width': 'quarter',
        'respond-to' : (
            'break-3': 'third',
            'break-2': 'half',
            'break-1': 'full'
        )
    ));
}
```