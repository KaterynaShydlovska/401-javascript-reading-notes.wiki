**What is ‘children’?**

this.props.children does is that it is used to display whatever you include between the opening and closing tags when invoking a component.


javascript
```
//App.js
render () {
  return (
    <div className='container'>
      <Picture key={picture.id} src={picture.src}>
          //what is placed here is passed as props.children  
      </Picture>
    </div>
  )
}
```

Instead of invoking the component with a self-closing tag <Picture /> if you invoke it will full opening and closing tags <Picture> </Picture> you can then place more code between it.

This de-couples the <Picture> component from its content and makes it more reusable.


React has a powerful composition model, and we recommend using composition instead of inheritance to reuse code between components.

