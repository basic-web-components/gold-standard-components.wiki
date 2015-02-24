# Focusable

_If the component is interactive, can you navigate to — and through — the component using Tab and Shift+Tab?_

All browsers support the use of Tab to navigate the keyboard focus forward through the document's tab order (and Shift+Tab to navigate backward through that order). It is often the case that a web component will automatically pick up baseline support for focusability, but there are some complexities.

## Inheriting focusability

## Setting tabIndex on the overall component

```
Polymer({

  ready: function() {
    if (this.getAttribute("tabIndex") == null) {
      this.tabIndex = -1;
    }
  }
  
});
```

## Setting tabIndex on an child element which isn't normally interactive

```
<template>
  <div tabIndex="-1">
    ...
  </div>
</template>
```

## Focus rectangle

Treating the entire component as a focusable object

```
Search Box example
```

## Focus order

If the component has multiple focusable elements, is the observed tab order reasonable?