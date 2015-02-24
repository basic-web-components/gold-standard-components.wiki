# Focusable

_If the component is interactive, can you navigate to — and through — the component using Tab and Shift+Tab?_

All browsers support the use of Tab to navigate the keyboard focus forward through the document's tab order (and Shift+Tab to navigate backward through that order). It is often the case that a web component will automatically pick up reasoanble support for this, but you should be aware of some complexities.

## Inheriting focusability

## Setting tabIndex on the overall component

```
Polymer({

  ready: function() {
    if (this.getAttribute("tabIndex") == null) {
      // No tabIndex specified; use default value.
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
:host(:focus) {
  outline: 1px dotted; /* Safari/IE */
  outline: auto 5px -webkit-focus-ring-color; /* Chrome/Webkit */
}
```

## Focus order

If the component has multiple focusable elements, is the observed tab order reasonable?