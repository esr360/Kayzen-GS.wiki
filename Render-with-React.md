* [Basic Example](#basic-example)
* [Configuration](#configuration)
* [Column Types](#column-types)
* [Column Width](#column-width)
* [Responsiveness](#responsiveness)
* [Custom Row/Column HTML Tag](#TODO)
* [Stack Columns](#stack-columns)
* [Reverse Columns](#reverse-columns)

## Basic Example

```jsx
import React from 'react';
import ReactDOM from 'react-dom';
import { Row, Column } from 'kayzen-gs';

const PortfolioItems ({ columnWidth, items }) => (
    <Row className='portfolio-items' column-width={columnWidth}>
        {items.map(({ image, caption }, index) => (
            <Column className='portfolio-item'>
                <img src={image} alt={caption} />
                <div className='caption'>{caption}</div>
            </Column>
        ))}
    </Row>
);

const items = [
    {image: '/PATH/TO/IMAGE1.JPG', caption: 'Image 1 caption'},
    {image: '/PATH/TO/IMAGE2.JPG', caption: 'Image 2 caption'},
    {image: '/PATH/TO/IMAGE3.JPG', caption: 'Image 3 caption'}
];

ReactDOM.render(
    <PortfolioItems columnWidth={4} items={items} />, 
    document.getElementById('portfolioItems')
);
```

##### Output:

```html
<div class="row portfolio-items">
    <div class="span-4 portfolio-item">
        <img src="/PATH/TO/IMAGE1.JPG" alt="Image 1 caption" />
        <div class="caption">Image 1 caption</div>
    </div>
    <div class="span-4 portfolio-item">
        <img src="/PATH/TO/IMAGE2.JPG" alt="Image 2 caption" />
        <div class="caption">Image 2 caption</div>
    </div>
    <div class="span-4 portfolio-item">
        <img src="/PATH/TO/IMAGE3.JPG" alt="Image 3 caption" />
        <div class="caption">Image 3 caption</div>
    </div>
</div>
```

## Configuration

Both the `<Column>` and `<Row>` components have access to the [Kayzen-GS configuration](https://github.com/esr360/Kayzen-GS/wiki/Configuration).

### Default Configuration

Default configuration is imported from [config.json](https://github.com/esr360/Kayzen-GS/blob/master/src/config.json)

### Custom Configuration

Custom configuration should be passed to the [Global](https://nodejs.org/api/globals.html#globals_global)/[Window](https://developer.mozilla.org/en-US/docs/Web/API/Window) object, where it will be read by the components:

```
global.UI.config.grid
```

> Kayzen-GS was built for [One-Nexus](https://github.com/esr360/One-Nexus/), which exposes the [`UI.config` object](https://github.com/esr360/One-Nexus/blob/master/src/ui/modules/utilities/grid/grid.js#L12)

#### Example

```jsx
import React from 'react';
import ReactDOM from 'react-dom';
import { Row, Column } from 'kayzen-gs';

global.UI.config.grid['row-namespace'] = 'gridRow';
global.UI.config.grid['col-namespace'] = 'gridColumn';

ReactDOM.render(
    <Row>
        <Column width={6}>Column 1</Column>
        <Column width={6}>Column 2</Column>
    </Row>, 
    document.getElementById('portfolioItems')
);
```

##### Output

```html
<div class="gridRow">
    <div class"gridColumn-6">Column 1</div>
    <div class"gridColumn-6">Column 1</div>
</div>
```

## Column Types

### Block Columns

> [Learn more](https://github.com/esr360/Kayzen-GS/wiki/Block-Columns) about block columns

```jsx
<Row block>...</Row>
```

### Flow Columns

> [Learn more](https://github.com/esr360/Kayzen-GS/wiki/Flow-Columns) about flow columns

```jsx
<Row flow>...</Row>
```

### Magic Columns

> [Learn more](https://github.com/esr360/Kayzen-GS/wiki/Magic-Columns) about magic columns

```jsx
<Row magic>...</Row>
```

### No-Gutter Columns

> [Learn more](https://github.com/esr360/Kayzen-GS/wiki/No-Gutter-Columns) about no-gutter columns

```jsx
<Row no-gutter>...</Row>
```

## Column Width

Column width can either be handled by the `<Row>` component. or the `<Column>` component.

### Handle Column-Width by Row

> Use this method if all columns will have the same width

```jsx
<Row column-width={4}>
    <Column>Column 1</Column>
    <Column>Column 2</Column>
    <Column>Column 3</Column>
</Row>
```

##### Output

```html
<div class="row">
    <div class="span-4">Column 1</div>
    <div class="span-4">Column 2</div>
    <div class="span-4">Column 3</div>
</div>
```

#### Adaptive Columns

> [Learn more](https://github.com/esr360/Kayzen-GS/wiki/Block-Columns) about adaptive columns

```jsx
<Row column-width={{
    'default': 3,
    'break-1': 'full', 
    'break-2': 'half', 
    'break-3': 'third'
}}>
    <Column>Column 1</Column>
    <Column>Column 2</Column>
    <Column>Column 3</Column>
    <Column>Column 4</Column>
</Row>
```

##### Output

```html
<div class="row row-flow">
    <div class="span-3 break-1-full break-2-half break-3-third">Column 1</div>
    <div class="span-3 break-1-full break-2-half break-3-third">Column 2</div>
    <div class="span-3 break-1-full break-2-half break-3-third">Column 3</div>
    <div class="span-3 break-1-full break-2-half break-3-third">Column 4</div>
</div>
```

### Handle Column-Width by Column

```jsx
<Row>
    <Column width={3}>Column 1</Column>
    <Column width={6}>Column 2</Column>
    <Column width={3}>Column 3</Column>
</Row>
```

##### Output

```html
<div class="row">
    <div class="span-3">Column 1</div>
    <div class="span-6">Column 2</div>
    <div class="span-3">Column 3</div>
</div>
```

#### Adaptive Columns

> [Learn more](https://github.com/esr360/Kayzen-GS/wiki/Block-Columns) about adaptive columns

```jsx
<Row>
    <Column width={{
        default: 3,
        'break-1': 'full', 
        'break-2': 'half',
        'break-3': 'third'
    }}>Column</Column>

    <Column width={{
        default: 3,
        'break-1': 'full', 
        'break-2': 'half',
        'break-3': 'third'
    }}>Column</Column>

    <Column width={{
        default: 3,
        'break-1': 'full', 
        'break-2': 'half',
        'break-3': 'third'
    }}>Column</Column>

    <Column width={{
        default: 3,
        'break-1': 'full', 
        'break-2': 'half',
        'break-3': 'third'
    }}>Column</Column>
</Row>
```

##### Output

```html
<div class="row row-flow">
    <div class="span-3 break-1-full break-2-half break-3-third">Column</div>
    <div class="span-3 break-1-full break-2-half break-3-third">Column</div>
    <div class="span-3 break-1-full break-2-half break-3-third">Column</div>
    <div class="span-3 break-1-full break-2-half break-3-third">Column</div>
</div>
```

## Responsiveness

* See the [Stack Columns](#stack-columns) section
* See the Adaptive Column sections [[Row](#TODO), [Column](#TODO)]

## Custom Row/Column HTML Tag

By default rows and columns will render as HTML `<div>`'s. To set a custom tag, use the `tag` prop:

```jsx
<Row tag='section'>
    <Column tag='article' width={4}>...</Column>
    ...
</Row>
```

##### Output

```html
<section class="row">
    <article class="span-4">...</article>
    ...
</section>
```

## Stack Columns

> [Learn more](https://github.com/esr360/Kayzen-GS/wiki/Block-Columns) about stacking columns

```jsx
<Row stack='break-2'>
    ...
</Row>
```

#### Disable Column Stacking

```jsx
<Row stack={false}>
    ...
</Row>
```

## Reverse Columns

> [Learn more](https://github.com/esr360/Kayzen-GS/wiki/Block-Columns) about reversing column order

```jsx
<Row reverse>
    ...
</Row>
```