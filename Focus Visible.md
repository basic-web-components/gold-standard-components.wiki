[Checklist](Home) &raquo; [Accessibility](Home#Accessibility)

# Can you easily see when the component has focus?

## Preserve standard focus indicator

By default, the browser will provide your component's input elements with a default focus indicator, e.g., a dotted or glowing rectangle. In most circumstances, you should leave this behavior in place. You usually should *not* hide or change the focus rectangle.

## Show focus on the entire component as a focusable element

One exception to this rule is if you want to treat the entire component as a single, focusable element.

Consider a typical spinner component that contains Up and Down buttons. In this situation, it's helpful to make the entire component focusable as a unit. This lets the user tab through it with a single keystroke, rather than forcing them to tab through each button element separately.

In the example below, the component turns off the focus rectangle on the buttons. If the user clicks/taps on the buttons, they won't see the focus on the individual button. Instead, the component itself will receive the focus. Accordingly, the component shows a focus rectangle on the top-level host element.

*** TODO: Confirm this example works ***

[Demo](http://jsbin.com/zuvemi/edit)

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
      
    });
    </script>
    </polymer-element>

Note that the component also makes itself focusable by setting the tabIndex attribute. See [[Focusable]] for more details.
