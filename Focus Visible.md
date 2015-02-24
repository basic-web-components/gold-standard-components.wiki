_Can you easily see when the component has focus?_

## Preserve standard focus indicator

By default, the browser will provide your component's input elements with a default focus indicator, e.g., a dotted or glowing rectangle. In most circumstances, you should leave this behavior in place. You usually should *not* hide or change the focus rectangle.

## Show focus on the entire component as a focusable element

One exception to this rule is if you want to treat the entire component as a single, focusable element.

Consider a typical spinner component that contains Up and Down buttons. In this situation, it's helpful to make the entire component focusable as a unit, rather than forcing your user to have to tab through each of those buttons separately.
```
<polymer-element name="sample-spinner">
<template>
  <style>
  :host(:focus) {
    outline: 1px dotted; /* Safari/IE */
    outline: auto 5px -webkit-focus-ring-color; /* Chrome/Webkit */
  }

  button {
    outline: none;
  }
  </style>
  <button id="up">Up</button>
  <button id="down">Down</button>
</template>
<script>
Polymer({

  ready: function() {
    if (this.getAttribute("tabIndex") == null) {
      // No tabIndex specified; use default value.
      this.tabIndex = -1;
    }
  }
  
});</script>
</polymer-element>
```

