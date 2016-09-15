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