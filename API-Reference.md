The **Clay Space Edit** plugin is a component itself which runs client-side Javascript only when you are in edit mode. It taps into [Kiln's plugin event system](https://github.com/nymag/clay-kiln#plugins) to manipulate component selectors and add additional functionality. To accomplish this the edit experience requires certain HTML classes and data attributes be on each Logic component, as well as a certain structure to your Space and Logic's `schema.yml` files. Each requirement is is documented individually below:

- [[Schema & Component Requirements]]
- HTML Classes (https://github.com/nymag/clay-space-edit/issues/39)
- Data Attributes
