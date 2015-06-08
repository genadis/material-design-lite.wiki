BEM stands for Block, Element, Modifier. It is a method used to construct CSS class-names so they are consistent, isolated, and expressive. A few good resources for learning more about BEM methods are:
* [CSSWizardry](http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/)
* [CSS-Tricks](https://css-tricks.com/bem-101/)
* [Smashing Magazine](http://www.smashingmagazine.com/2012/04/16/a-new-front-end-methodology-bem/)

These are great resources that simplify the data needed to understand BEM. If you want to read the methodology from the inventors, [Yandex provides *the* resource](https://en.bem.info/). This holds no bars and goes way beyond just the CSS and into the full JavaScript setup they use as well.

## For MDL

Project classnames should follow these guidelines:

1. Start each classname developers use with `mdl-`. This provides a solid namespace of any provided classes so they have the least chance to collide with other projects.
1. Take the name of the component, convert to lowercase and hyphenate. For example: Data Tables becomes `data-tables`. This becomes your block.
1. Break the element down into logical pieces. Typically this can be done by looking at the specification and seeing how it breaks parts down.
1. Once parts are settled, name them as closely as you can to how the specification names them. These become your elements.
1. Finally, add any modifiers where the specification allows multiple forms of an item.