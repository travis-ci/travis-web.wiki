WIP
This is my attempt to create a styleguide for Travis CI.

I'll try to things smacss style. But bear with me.

We'll have *base* style for elements. That includes default colors, font-sizes/-families, links, forms, headlines etc.
*Components* are modular elements that can appear on different pages.  Like the navigation, logo, dropdowns, tabs, accordions, sidebars etc. Naming-convention would be .component, .component-element, .component--variant, .component-element--variant 
*Layouts* position components on pages and glue them together.
*States* indicate a different state of an element/component (usually toggled with js), I prefix them with is-, like .is-open .is-hidden .is-moving

----

Base style rules

Links, text-decoration on hover
