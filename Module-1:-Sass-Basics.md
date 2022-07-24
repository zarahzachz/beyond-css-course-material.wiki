> This section of the course covers the fundamentals of Sass, from the very basics of getting it up and running on your system.

## Introduction to Sass 

### Installing Sass

- Today, the only active version of Sass is Dart Sass
- When other Sass versions (Ruby Sass, LibSass, Node Sass) stop being updated, it can result in problems where newer functionality doesn't work
- Node Sass was built on LibSass, which has been deprecated for a long time and is missing new features/isn't compatible with modern CSS features like `min()` and `max()`

### Sass vs SCSS

- _Stylistically Awesome Style Sheets_ thing is a backronym and Sass doesn't stand for anything
- SCSS stands for _Sassy CSS_
- Sass came before SCSS
- Sass is known as the _indented syntax_ because it relies on indentation instead of brackets and semicolons
- SCSS has all the abilities of Sass, but with CSS syntax

Sass example:

```sass
$brand-clr: red

body
  background-color: $brand-clr
  
  span
    color: $brand-clr

```

SCSS example:

```scss
$brand-clr: red;

body {
  background-color: $brand-clr;
  
  span {
    color: $brand-clr;
  }
}

```

### Sass vs. CSS comments

- Single-line Sass comments aren't compiled into CSS

Comment examples:

```scss
/* I am a traditional CSS comment */

// I am a SCSS comment and will only appear inside a SCSS file //
```

### What are source maps?

- Source maps are useful in a dev env, but shouldn't make it into a prod env
- Source maps can be turned off

## Nesting

### A core feature of Sass

- There are ways to use nesting that don't result in descendant selectors (parent selector, `&`)
- Nesting is coming to native CSS and is currently in First Public Working Draft
- The current draft has it looking like Sass nesting, so if released in this state it could break nesting in Sass

### Nesting properties

Property nesting example:

```scss
a {
  text: {
    transform: uppercase;
    decoration: none;
  }
}

/*
** Compiles to:
**
** a {
**   text-transform: uppercase;
**   text-decoration: none;
** }
*/
```

The semicolon is very important to making this syntax work as it lets Sass know you're nesting properties instead of selectors

### Nesting can cause problems

- Nesting can create overly specific selectors with high specificity
- Most people say never nest more than 2-3 levels deep
- If you wouldn't write a selector like that in CSS, don't use nesting to create that when writing SCSS
- Using `&` to create selectors makes searching hard because the actual class doesn't match what was written in the SCSS file

### Using a trailing `&`

This one's hard to articulate, but I'm going to do my best.

A trailing `&` won't be used too often, but can be super helpful when applied to utility classes that impact certain elements. It basically redefines the context of how the utility class behaves when a specific element is used with it instead of the other way around.

Some examples are helpful here.

```scss
p {
  max-width: 60ch;

  // Applying this rule here is saying:
  // Within the context of a `p`, margin-inline should be auto
  // This prevents splitting the styles of `p` up into different sections 
  .text-centered & {
    margin-inline: auto;
  }
}

.text-centered {
  text-align: center;

  // You wouldn't put style overrides for `p` here because it
  // splits the styles up for `p` too much
}
```

`:has()` is different from what we're doing here, which is modifying things in different contexts, but keeping all the CSS for a selector in one place.

### Nesting media queries

- Will increase size of CSS file, but due to server-side optimizations that most hosts do behind the scenes it shouldn't impact the file the end-user is getting
- CSS DX is typically safe, worry about image and JS optimizations instead

### Staying organized

Rule of thumb:
- Start with all the styling of an element itself
- Style nested elements, avoiding nesting more than 1 level
- Media queries at the end of parent selector, including for nested selectors

## Variables

### Variables and the cascade

- SCSS variables work with the cascade
- Variables can be scoped to selectors, but they're only available within the selector they're defined and nowhere else
- Any variable that's declared inside a rule is only available there and isn't scoped to that selector like a custom property is
- CSS properties all the redefined variable to cascade to children - in general only use global Sass variables unless you have a reason not to
- You generally want to stick to globally defined variables and that they're affected by the cascade

### Variables vs. custom properties

- Custom properties cannot be used as media query breakpoints, whereas variables can
- Variables don't exist in compiled CSS (they're pre-rendered) whereas custom properties do
- Variables don't have to exist within a selector, custom props do
- Can't locally scope variables to a selector (?)
- If variables aren't called anywhere, they won't render in your CSS, custom props will

## Sass and colors

### Sass takes over some of the CSS color functions

- When you use CSS functions (i.e., rgb()) in Sass, it's not using the CSS version
- There are three global Sass functions:
  - `hsl()`/`hsla()`
  - `rgb()`/`rgba()`
  - `if()`
- `rgb()` and `hsl()` convert to hex
- `rgba()` will be `rgb()`
- `hsla()` will be `rgba()`
- These conversions help in supporting older browsers
- You can use hex values and color names in `rgb()`/`rgba()` but not `hsl()`/`hsla()`

### Problems to avoid

- Sass requires comma separated color syntax
- You can't do the mix-and-match `rgb()` stuff mentioned above if you don't have an alpha (not really a problem since you'll probably use the variable/hex/color name instead of a function in this case)

### Color functions and custom properties

You can't use custom properties with hex values within Sass color functions. This is because custom properties are live variables the browser references and variables are compiled before the browser even sees them.

The work around is to always use rgb or hsl values with your custom properties.