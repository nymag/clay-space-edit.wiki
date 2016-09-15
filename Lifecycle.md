If you haven't run through the [[ Terminology|Terminology ]] page yet, make sure you do that. This page builds off those concepts as well as some core concepts in Clay to finalize our understanding of how a Space and Logic work together to make conditional rendering possible.

## Render
Whenever a component is rendered it has the option of passing through a function in the Component's `server.js` file. At this point, you have the ability to perform tests on the component's data to determine if a component should be displayed. Let's look at an example using a component called `related-stories`

```
// Related Stories Component
related-stories
├── bootstrap.js
├── client.js
├── schema.yml
├── server.js
├── template.nunjucks
└── styles.scss
```

## Sample Server.js File
Below is a sample `server.js` file with one function that runs when a component is rendered. The data for the specific instance of the component is retrieved from the database, but before the response is returned we have the chance to perform modifications on the data (see the `TODO` comment).

```javascript
// Basic server.js file
var db = require('../../services/db'),

function get(ref, locals) {
  return db.get(ref)
    .then(JSON.parse)
    .then(function (data) {
      // At this point, the `data` object is the data 
      // specific to the instance of the component

      // TODO: Add in testing logic here!
      return data;
    });
}

module.exports = get;
```

Whenever you return the `data` object, you can return the object untouched, or you can add new properties to the object. The modified `data` object is what will be what makes up the [[Component List|Component & Component List]] which a [[Filter | Filter]] can use to determine if a component should be displayed. It's this combination of a **Component List + Filter + [[ Logic | Logic]]** which enables a [[Space|Space]] to perform its magic, and it's this pattern that allows **Clay Space Edit** to provide an editing UI around conditional logic.


## Implementing A Logic
It should be noted that this server-side logic should not be implemented in every component you want in a Space, but only in  your Logic components. This allows you to build Filters and Logics which work together in predictable manners. The process for developing a Space and its corresponding Logic component might look like this:

1. Determine the type of logic(s) you need. Is it based on categories? Author(s)? Time?
2. Write the `schema.yml` file for your Logic component. Add all the properties you will need to determine if something passes.
3. Make your filter. Does only 1 Logic win in a Space? Or do multiple? A Filter will determine this!
4. Write the logic checker in your Logic's `server.js` file.

If all things are done properly then you should have a properly working Space! There are more details regarding the API for the editing experience, but following those steps will get you as far as proper rendering when a user visits your page. We're now going to move on to how to make the edit experience work for you with the assumption that this all works properly. 