Like [Kiln](https://github.com/nymag/clay-kiln), Clay Space Edit is a component which runs on the client-side in edit mode only. Because of this, information needs to be exposed in the markup of the page for this component to hook into. Rather than use classes to target elements, data attributes are used so that more information can be passed to the Edit experience. 


## Required Data Attributes

- `data-space`: this attribute needs to be applied to the root element of your Space component. This attribute is used when Logics need to look up in the DOM to find their parent Space.
- `data-logic`: this attribute needs to be applied to the root element of your Logic component. It is used when the controller for a Space needs to look inside of itself and find all its Logic children.

## Optional Data Attributes
- `data-logic-active`: used to denote a Logic whose tests have passed. This is optional because the Edit experience will function without it but, on page load, the first active Logic in a component list will be displayed for editing.
- Any attributes that pull in icons from the Icon Set