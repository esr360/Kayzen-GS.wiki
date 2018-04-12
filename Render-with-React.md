* [Basic Example](#basic-example)
* [Configuration](#configuration)
* [Column Types](#column-types)
* [Column Width](#column-width)
* [Responsiveness](#responsiveness)
* [Custom Row/Column HTML Tag](#TODO)
* [Stack Columns](#stack-columns)
* [Reverse Columns](#reverse-columns)

### Basic Example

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
    <PortfolioItems columnWidth={4} items={items} />, document.getElementById('react')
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