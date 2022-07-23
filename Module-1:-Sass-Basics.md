> This section of the course covers the fundamentals of Sass, from the very basics of getting it up and running on your system.

## Introduction to Sass 

### Installing Sass

- Today, the only active version of Sass is Dart Sass
- When other Sass versions (Ruby Sass, LibSass, Node Sass) stop being updated, it can result in problems where newer functionality doesn't work
- Node Sass was built on LibSass, which has been deprecated for a long time and is missing new features/isn't compatible with modern CSS features like `min()` and `max()`

### Sass vs SCSS

- _Stylistically Awesome Style Sheets_ thing is a backronym and Sass doesn't stand for anything
- SCSS stands for _Sassy CSS_
- Sass came first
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

