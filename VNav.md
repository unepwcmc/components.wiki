#VNav

##Outline
VNav is a simple nav that can be both a burger nav and nav bar. It also allows for dropdown nav items.

##Props

```
TYPES
----------
Page: {
  id: Number|String
  label: String
  url?: String
  children?: Page[]
}

PROPS
----------

// the nav will always be styled as a burger nav, regardless of screen size
isAlwaysBurger: Boolean

pages: Page[]
```