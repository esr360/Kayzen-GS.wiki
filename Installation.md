### Installation

#### Plain CSS

You can download the complete grid-system compiled with the [default options](#options) and simply load it on your page:

> [Download kayzen-gs.css (19kb)](dist/kayzen-gs.css)

> [Download kayzen-gs.min.css (15kb)](dist/kayzen-gs.min.css)

#### Using Sass

> Kayzen-GS requires **Sass 3.3+**

Or you can import the Kayzen-GS library into your project and create the grid system yourself (with any custom options you may require):

##### Via NPM

```
npm install Kayzen-GS --save
```

```css
@import '../node_modules/Kayzen-GS/dist/kayzen-gs';
```

##### Via Bower

```
bower install Kayzen-GS --save
```

```css
@import '../bower_components/Kayzen-GS/dist/kayzen-gs';
```

##### As Git Submodule

```
git submodule add https://github.com/esr360/Kayzen-GS.git vendor
```

```css
@import '../vendor/Kayzen-GS/dist/kayzen-gs';
```

##### Via Git Clone

```
git clone https://github.com/esr360/Kayzen-GS.git
```

```css
@import '../Kayzen-GS/dist/kayzen-gs';
```

##### Download

> [Download _kayzen-gs.scss](dist/_kayzen-gs.scss)

```css
@import 'PATH/TO/kayzen-gs';
```

---

Once loaded, create the grid-system by including the `kayzen-gs` mixin, where you can pass any custom [options](#options):

```scss
// Using default options
@include kayzen-gs();
```

```scss
// Using custom options
@include kayzen-gs((
    'options' : (
        'columns'       : 16,
        'col-namespace' : 'col'
    ),
    'settings' : (
        'old-ie'        : true,
        'pull-columns'  : false,
        'push-columns'  : false
    )
));
```

If you want to create the grid system automatically (with default options) when you import the `_kayzen-gs.scss` file, instead import the `_include-kayzen-gs.scss` file:

```css
@import '../Kayzen-GS/dist/include-kayzen-gs';
```