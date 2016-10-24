Like [Kiln](https://github.com/nymag/clay-kiln), Clay Space Edit is a component which runs on the client-side in edit mode only. Because of this, information needs to be exposed in the markup of the page for this component to hook into. Rather than use classes to target elements, data attributes are used so that more information can be passed to the Edit experience. The required and optional data attributes are listed below and very minimal examples of a Space and Logic are included below that. 

## Required Data Attributes

- `data-space`: this attribute needs to be applied to the root element of your Space component. This attribute is used when Logics need to look up in the DOM to find their parent Space.
- `data-logic`: this attribute needs to be applied to the root element of your Logic component. It is used when the controller for a Space needs to look inside of itself and find all its Logic children.
- `data-kiln-hidden`: hides a component from Kiln so that a user cannot select it using the arrows provided in the selector or via the page component search. This is necessary because _technically_ a user is not aware of either the Space or Logic components, so we want to make them inaccessible to the user since we're hiding those selectors anyways. This should be added to the Space and Logic components.

## Optional Data Attributes
- `data-logic-active`: used to denote a Logic whose tests have passed. This is optional because the Edit experience will function without it but, on page load, the first active Logic in a component list will be displayed for editing.
- `data-space-browse-title="<YOUR_TITLE_HERE>"`: used to set the title of the Browse pane so that it can be descriptive for your Space implementation.
- Any attributes that pull in icons from the [[ Icon Set ]]


## Example

An example of a Space is provided below. Things to note: 

- In edit mode, we render both the `data-space` and `data-kiln-hidden` attributes
- The full component list is rendered when in edit mode, in regular mode the component list is passed through a filter called `displaySelf`. This filter can be swapped out for whichever filter your Space requires.

```html
<div data-uri="{{ _ref or _self }}" {{ 'data-space data-kiln-hidden' if locals.edit }} class="clay-space-example">
  {% if locals.edit %}
    {{ embed(state.getTemplate('clay-component-list'), content, state) | safe }}
  {% else %}
    {{ embed(state.getTemplate('clay-component-list'), content | displaySelf, state) | safe }}
  {% endif %}
</div>
```

The corresponding Logic component is below. Things to note:

- The component is rendered every time in edit mode or if its data has a property called `displaySelf` set to `true`. This property name is arbitrary and determined by however you write your `server.js` file for the Logic component
- Data attributes are only rendered in edit mode so as not to clutter the DOM in view mode
- The `data-logic-active` is mapped to the same `displaySelf` value as the top `if` statement.
- The data of the embedded component is rendered via the ✨Component component✨

```html
{% if locals.edit or displaySelf %}
<div data-uri="{{ _ref or _self }}"
  class="clay-space-example-logic"
  {% if locals.edit %}
  data-logic
  data-kiln-hidden
  {{ 'data-logic-active' if displaySelf }}
  {% endif %}>
  {{ embed(state.getTemplate('component'), embededComponent, state) | safe }}
</div>
{% endif %}
```

## Summary

The trick in creating your own Space is understanding the relationship between the [[ Lifecycle ]] of a component and templating data so that only the proper data is rendered when in edit mode and when not in edit mode. 