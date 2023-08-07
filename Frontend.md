- [HTML5](#html5)
  * [Link on a page](#link-on-a-page)
- [CCS3](#ccs3)
  * [Specificity](#specificity)
  * [Combinators](#combinators)
    + [Adjacent sibling `+`](#adjacent-sibling-)
    + [General sibling `~`](#general-sibling-)
    + [Child `>`](#child-)
    + [Descendant](#descendant)
  * [Selectors](#selectors)
    + [Attribute selectors](#attribute-selectors)
      - [Element with attribute](#element-with-attribute)
      - [Element with specific attribute value](#element-with-specific-attribute-value)
      - [Element with specific attribute value in list](#element-with-specific-attribute-value-in-list)
      - [Element with specific attribute value prefix](#element-with-specific-attribute-value-prefix)
      - [Element with specific attribute value suffix](#element-with-specific-attribute-value-suffix)
      - [Element containing specific attribute value](#element-containing-specific-attribute-value)
  * [Box Model](#box-model)
  * [Units](#units)
  * [Flexbox](#flexbox)
    + [Example of Menu with Flexbox](#example-of-menu-with-flexbox)
  * [Grid](#grid)
    + [Grid a Form](#grid-a-form)
  * [CSS Tips & Tricks](#css-tips-tricks)
    + [Styling checkbox](#styling-checkbox)
    + [Styling buttton](#styling-buttton)
    + [Badge at corner](#badge-at-corner)
- [Web Components](#web-components)
- [References](#references)

## HTML5

### Link on a page
```html
<nav>
    <a href="#intro">Intro</a>
</nav>
<section id="intro">
    <p>This is intro</p>
</section>
```

## CCS3
Cascading style sheets = multiple rules can be applied to a single element.

### Specificity
Specificity is all about resolving conflicts that arise from multiple CSS rules which target the same element.

1. in-line styles
2. #ID selectors
3. .class, :pseudo-class and [attribute] selectors
4. <tag> and ::pseudo-element selectors
5. appearance top-to-bottom

### Combinators
Allow you to combine two selectors in a dependent way.

#### Adjacent sibling `+`
```css
h2 + p { /* p coming directly after h2 */
    color: red;
}
```
```html
<div>
    <h2>Header</h2>
    <p>**Red**</p>
    <h2>Header</h2>
    <div>Div</div>
    <p>Regular</p>
    <h2>Header</h2>
    <p>**Red**</p>
</div>
```

#### General sibling `~`
```css
h2 ~ p { /* p coming somewhere after h2 */
    color: red;
}
```
```html
<div>
    <h2>Header</h2>
    <p>**Red**</p>
    <h2>Header</h2>
    <div>Div</div>
    <p>**Red**</p>
</div>
```

#### Child `>`
```css
div > p { /* p direct inside div */
    color: red;
}
```
```html
<div>
    <h2>Header</h2>
    <p>**Red**</p>
    <section>
        <p>Regular</p>
    </section>
    <p>**Red**</p>
</div>
```

#### Descendant
```css
div p { /* p anywhere inside div */
    color: red;
}
```
```html
<div>
    <p>**Red**</p>
    <section>
        <p>**Red**</p>
    </section>
</div>
```

### Selectors
#### Attribute selectors
##### Element with attribute
```css
[type] { }
```
```html
<input type="text">
```
##### Element with specific attribute value
```css
[type="email"] { }
```
```html
<input type="email">
```
##### Element with specific attribute value in list
```css
[lang~="en"] { }
```
```html
<p lang="en cs">
```
##### Element with specific attribute value prefix
```css
[href^="#"] { }
```
```html
<a href="#index">link</a>
```
##### Element with specific attribute value suffix
```css
[href$=".com"] { }
```
```html
<a href="http://example.com">link</a>
```
##### Element containing specific attribute value
```css
[href*="example"] { }
[href*="example" i] { } /* case-insensitive */
```
```html
<a href="http://example.com">link</a>
<a href="http://EXAMPLE.com">link</a>
```

### Box Model
```css
box-sizing: content-box; /* width/height = content */
box-sizing: border-box; /* width/height = content + padding + border */
```
```
+---------------------+
|        margin       |
|  +---- border ----+ |
|  |     padding    | |
|  | +------------+ | |
|  | |   content  | | | 
|  | +------------+ | |
|  +----------------+ |
+---------------------+
```

### Units
- `px` pixels
- `%` percentages 
- `rem` root em - relative to default font size
- `em` em
- `vw` viewport width - percentages always related to vieport
- `vh` viewport height - percentages always related to vieport

While em is relative to the font-size of its direct or nearest parent, rem is only relative to the html (root) font-size.

### Flexbox
```css
.flex-box {
    display: flex;
    height: 200px;
    flex-direction: row; /* x is main axis, default */
    /* flex-direction: column;  y is main axis */
    flex-wrap: wrap;
    align-items: center;     /* cross axis */
    justify-content: center; /* main axis */ 
    align-content: center; /* alignment for wrapping */
}
```

![Alignment in CSS](https://raw.githubusercontent.com/ttulka/technologies/master/assets/alignment-in-css.png)

#### Example of Menu with Flexbox
```css
/* menu
+----------------------------------------------------+
| [menu1]        [menu2    [item]   [item]   [item]] |
+----------------------------------------------------+
*/
.menu {
    display: flex;
    align-items: center;
    justify-content: space-between;
}
.menu2 {
    display: flex;
    flex-basis: 80%;
    justify-content: space-around;
}
```

### Grid
```
[     el1    ]
[el4][  el2  ]
[  el5  ][el3]
```
```html
<div class="grid">
    <div class="el1"></div>
    <div class="el2"></div>
    <div class="el3"></div>
    <div class="el4"></div>
    <div class="el5"></div>
</div>
```
```css
.grid {
    display: grid;
    grid-gap: 10px;
    grid-template-columns: 1fr 20% 10rem;
    grid-template-rows: repeat(3, 25%);
    /* grid-auto-rows: minmax(5rm, auto); */
    grid-template-areas: "header header header"
                         ". main main"
                         "footer footer side";
}
.el1 {
    grid-area: header;
}
.el2 {
    grid-area: main;
}
.el3 {
    grid-area: side;
}
.el4 {
}
.el5 {
    grid-area: footer;
}
```

#### Grid a Form
```html
<form class="form">
    <label>First name:</label>
    <input name="firstname">
    <label>Last name:</label>
    <input name="lastname">
    <div class="form__checkbox">
        <input type="checkbox" id="agree" required>
        <label for="agree">Agree to <a href="">terms & conditions</a></label>
    </div>
    <button type="submit" class="button">Submit</button>
</form>
```
```css
.form {  /* mobile first */
    display: grid;
    grid-auto-rows: 2rem;
    grid-row-gap: 0.5rem;
    align-items: end;
}
@media (min-width: 40rem) {
    .form {
        margin: auto;
        width: 40rem;
        grid-template-columns: 10rem auto;
        grid-row-gap: 1rem;
        grid-column-gap: 0.5rem;
    }
    .form__checkbox {
        grid-column: span 2;
    }
    .form .button {
        grid-column: 2;
    }
}
```

### CSS Tips & Tricks
```css
:not(p) { color: blue; }
a:not(.active) { color: blue; }

background-size: cover; /* automatically finds out the ratio */
background-size: contain; /* full picture in the container */

text-decoration: underline wavy red; /* for error highlights */

:nth-of-type(5) { }
p:nth-of-type(odd) { }

/** bottom-up arrow */
::after {
    content: "";
    border: 1rem solid transparent;
    border-bottom-color: rgba(255, 255, 255, 0.5);
    margin-left: 0.5em;
    -webkit-transform: translateY(0.5em);
    transform: translateY(0.5em);
}

/** all properties to initial */
.header{
  all: initial;
  color: blue;
}

/** text laid out horizontally or vertically */
.side {
  writing-mode: vertical-rl;
}

/** background aligning to box model */
.bg {
  background-clip: content-box;
}

/** prevent user from selecting text */
.notcopy {
  user-select: none;
  -webkit-user-select: none;  /* Chrome & Safari all */   
  -moz-user-select: none;     /* Firefox all */   
  -ms-user-select: none;      /* IE 10+ */   
}

/** image or gradiend border */
.frame {
  border-image: url('diamonds.png') 30 / 19px round;
}
```

#### Styling checkbox
```css
input[type="checkbox"] {
    border: 1px solid gray;
    background: white;
    width: 1rem;
    height: 1rem;
    -webkit-appearance: none;
    -moz-appearance: none;
    appearance: none;
}
input[type="checkbox"]:checked {
    background: green;
}
input[type="checkbox"]:focus {
    outline: none;
}
```
#### Styling buttton
```css
button {
    background: green;
    color: white;
    font: inherit;
    border: 1.5px solid black;
    padding: 0.5rem;
    border-radius: 8px;
    font-weight: bold;
    cursor: pointer;
}
button:hover, button:active {
    background: white;
    color: green;
}
button:focus {
    outline: none;
}
button[disabled] {
    cursor: not-allowed;
    border: gray;
    background: silver;
    color: gray;
}
```

#### Badge at corner
```css
.card__badge {
    position: absolute;
    width: 12rem;
    top: 0;
    right: 0;
    margin: 0;
    color: white;
    background-color: red;
    padding: 0.5rem;
    text-align: center;
    transform: rotate(45deg) translate(3.5rem, -1rem);
    transform-origin: center;
}
```

## Web Components
```js
const template = document.createElement('template');
template.innerHTML = `
    <button type="button" class="buy">buy</button>
`;
customElements.define('buy-button', class extends HTMLElement {
    constructor() { // no attributes allowed
        super();    // mandatory
        // create private state
        this._id = Date.now();
        this._buttonListener = e => this._buyAction();
    }
    connectedCallback() {
        // create DOM
        this.appendChild(template.content.cloneNode(true));
        // initialize elements
        this._button = this.querySelector('.buy');
        // register listeners
        this._button.addEventListener('click', this._buttonListener);
    }
    disconnectedCallback() {
        // unregister listeners (clean up)
        this._button.removeEventListener('click', this._buttonListener);
    }
    set text(text) {
        // you can set the text like:
        // document.querySelector('buy-button').text = 'get it!';
        this._button.innerHTML = text;
    }
    // public & private methods
    _buyAction() {
        console.log('Buy button clicked');
        this.dispatchEvent(new CustomEvent('buy:clicked', 
            {detail: {buttonId: this._id}, bubbles: true}));
    }
});
```

## References 
- [Every HTML element in one post](https://www.patrickweaver.net/blog/a-blog-post-with-every-html-element/)
- [Reactive Frontend with Svelte](https://m.youtube.com/watch?v=AdNJ3fydeao)
- [Margin collapsing](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Box_Model/Mastering_margin_collapsing)
- [CSS Box Model](https://developer.mozilla.org/en-US/docs/Learn/CSS/Introduction_to_CSS/Box_model)
- [Pseudo Classes on the MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes)
- [Dive deeper into Pseudo Elements](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-elements)
- [CSS Filters](https://developer.mozilla.org/en-US/docs/Web/CSS/filter)
- [Basic Concepts of Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Basic_Concepts_of_Flexbox)
- [CSS Grid Layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout)
- [Styling images](https://www.w3schools.com/css/css3_images.asp)
- [Styling Form Elements](https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Styling_HTML_forms)
- [Using media queries](https://developer.mozilla.org/en-US/docs/Web/CSS/Media_Queries/Using_media_queries)
- [Modern CSS Solutions](https://moderncss.dev)
- [3D Transforms](https://desandro.github.io/3dtransforms/)
- [CSS Transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Transitions/Using_CSS_transitions)
- [CSS Animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Animations/Using_CSS_animations)
- [List of "transitionable" Properties](https://www.w3.org/TR/css-transitions-1/#animatable-properties)
- [Easing Functions Cheat Sheet](https://easings.net/)
- [CSS Counters](https://dev.to/eddyvinck/using-css-counters-is-easy-as-1-2-3-357k)
- [Web Component in 33 Ways](https://webcomponents.dev/blog/all-the-ways-to-make-a-web-component/)
- [Autoprefixer CSS](https://autoprefixer.github.io/)
- [Free HTML Templates](http://www.mashup-template.com/)
- Free icons: [1](https://lineicons.com), [2](https://www.flaticon.com), [3](https://svgbox.net)
- [CSS Vocabulary](http://apps.workflower.fi/vocabs/css/en)
- [Why your designer won’t make the logo bigger](https://uxdesign.cc/why-your-designer-wont-make-the-logo-bigger-7eb09e3d10b8)
- [Developing new Facebook](https://m.youtube.com/watch?v=WxPtYJRjLL0)
- [Social images using SVG](https://dev.to/georgedoescode/tutorial-create-generative-social-images-using-svg-2c47)
- [Canonical Tags](https://ahrefs.com/blog/canonical-tags)
- [A better way to structure React projects](https://www.freecodecamp.org/news/a-better-way-to-structure-react-projects/)
- https://omatsuri.app/ - CSS generators
- https://kraken.io/web-interface
- https://random.css-pattern.com/ - Random CSS pattern
- https://caniuse.com
- https://favicon.io
- https://a.singlediv.com
- https://cssgradient.io
- https://cssmatic.com/box-shadow
- http://www.hemingwayapp.com
- https://semantic-ui.com
- [Unicode character recognition](https://shapecatcher.com/)
- [Non-boring CSS gradients](https://non-boring-gradients.netlify.app/)
- [Ultimate web development resources](https://dev.to/kiranrajvjd/the-ultimate-web-developer-resources-list-200-resources-2gf5)
- [Hand crafted icons](https://khushmeen.com/icons.html)
- [Hyphen, en dash, em dash](https://www.punctuationmatters.com/en-dash-em-dash-hyphen/)
- CSS Art: [cabinet](https://codepen.io/lynnandtonic/pen/LYGjqOo), [3D room](https://codepen.io/ricardoolivaalonso/pen/mdPzrpe), [loaders](https://codepen.io/vineethtrv/pen/NWxZqMM), [toggles](https://codepen.io/oliviale/pen/xxboXzo), [sticky nav](https://codepen.io/bramus/pen/ExaEqMJ), [bear](https://codepen.io/agathaco/pen/zYBGXaz), [coffee](https://codepen.io/v_Bauer/pen/zYrBoJa), [add to cart](https://codepen.io/designcouch/pen/OJPdZxg), [video platform](https://codepen.io/TurkAysenur/pen/abvrNgx), [hover effect](https://codepen.io/argyleink/pen/poEjvpd), [glass card](https://codepen.io/creativeocean/pen/oNzjEYj), [light bulb](https://codepen.io/jh3y/pen/VwjgdLj), [typing](https://codepen.io/denic/pen/GRoOxbM), [sign up form](https://codepen.io/danielkvist/pen/LYNVyPL), [feedback smiles](https://codepen.io/aaroniker/pen/mdyYBPP), [poster zoom](https://codepen.io/petegarvin1/pen/YzWBbRx), [paper plane](https://codepen.io/aaroniker/pen/NWGZzXx), [neuomorphic](https://codepen.io/braydoncoyer/pen/yLyrWOq), [navigation](https://codepen.io/v_Bauer/pen/WNroMOq), [check link](https://codepen.io/aaroniker/pen/VwjexVy), [newspapers](https://codepen.io/oliviale/pen/BaoXOOP), [parallax effect](https://codepen.io/DuskoStamenic/pen/ZEvBKdw), [isopleths](https://codepen.io/Mamboleoo/pen/KKZRvEp)