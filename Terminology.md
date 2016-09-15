Here's some terminology you may already know, but it helps if we're talking about things in the same way. For the sake of explanation, we're going to try and discuss everything in terms of data and not the content that's displayed in the DOM. When we talk about two components just know that these components can be _ANYTHING_ that's specific to your site. Don't get bogged down in the details of your implementation, just imagine we're talking about some data.

## Component
When it comes down to it, a component is just an object of data. You get to define the properties of this object and how it's edited in a component's `schema.yml` file, but it's still just an object in the end.
```javascript
{
  title: 'My Component!',
  isAwesome: true
}
```

## Component List
There's already [some great documentation](https://github.com/nymag/clay-kiln/tree/master/behaviors#defining-component-lists) around the `_componentList` and how to create one, but for our purpose, we need to think of a `_componentList` in terms of its data structure. Most simply, a Component List is just an array and each item in the array is a Component (which is just an object).

```javascript
[
  {
    title: 'My Component!',
    isAwesome: true
  },
  {
    title: 'My Second Component!',
    isAwesome: true
  }
]
```
## Filter
A Filter exists in many different forms across the different server-side templating languages, but at its core, it is simply a function which accepts data and returns modified data. In this case, when we talk about a Filter we're talking about a function which accepts an array of Component data (a Component List) and returns a modified array based on some conditions you specify. Take the following Filter and Component List:
```javascript
function myFilter(arr) {
  return arr.filter(item => {
    return item.isAwesome;
  });
}


var myComponentList = [
  {
    title: 'My Component!',
    isAwesome: true
  },
  {
    title: 'My Second Component!',
    isAwesome: false
  }
];

var myFilteredArray = myFilter(myComponentList);
```
After passing the Component List through the Filter the value of `myFilteredArray` is: 
```javascript
[
  {
    title: 'My Component!',
    isAwesome: true
  }
]
```

## Space
The core of conditional rendering is a Space that you create. **A Space consists of two things**: a _Component List_ & a _Filter_. Creating this Space allows us to group conditional content so that we can control the editing experience of components that might conditionally occupy an area of your page, but it also allows us to be very specific in how we run our tests. You can have an unlimited number of Space components on your site, each with their own unique filter, the only requirement is that the name of each Space component begins with `clay-space`. Examples of Space names might be: 
- `clay-space-first-wins`
- `clay-space-check-for-awesome`
- `clay-space-literally-anything`

The last trick to a Space is that you _only want to apply your Filter when **not** in edit mode_. When you're not in edit mode this plugin will control the visibility of all the components in the Space, but first we need to render all the components to the DOM. Finally, here's an example of a very basic Space's template written in Nunjucks:
```javascript
<div data-uri="{{ _ref or _self }}" class="clay-space">
  {% if locals.edit %}
    {{ embed(state.getTemplate('clay-component-list'), content, state) | safe }}
  {% else %}
    {{ embed(state.getTemplate('clay-component-list'), content | myFilter, state) | safe }}
  {% endif %}
</div>
```
You can see that we're embedding a Component List in the Space and passing in the `content` Array. When not in edit mode the `content` array is being passed through a filter which is testing for some property, but in edit mode, all the components are getting rendered to the page. 