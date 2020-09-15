Components can refer to other components in their output. This lets us use the same component abstraction for any level of detail. A button, a form, a dialog, a screen: in React apps, all those are commonly expressed as components.

For example, we can create an App component that renders Welcome many times:

**`function Welcome(props) {`**

  **`return <h1>Hello, {props.name}</h1>;`**

**`}`**

**`function App() {`**

  **`return (`**

    **`<div>`**

      **`<Welcome name="Sara" />`**

      **`<Welcome name="Cahal" />`**

      **`<Welcome name="Edite" />`**

    **`</div>`**

  **`);`**

**`}`**

**`ReactDOM.render(`**

  **`<App />,`**

  **`document.getElementById('root')`**

**`);`**


Converting a Function to a Class

You can convert a function component like Clock to a class in five steps:

Create an ES6 class, with the same name, that extends React.Component.

Add a single empty method to it called render().

Move the body of the function into the render() method.

Replace props with this.props in the render() body.

Delete the remaining empty function declaration.




HTML form elements work a little bit differently from other DOM elements in React, because form elements naturally keep some internal state. For example, this form in plain HTML accepts a single name:

**`<form>`**

  **`<label>`**

    **`Name:`**

    **`<input type="text" name="name" />`**

  **`</label>`**

  **`<input type="submit" value="Submit" />`**

**`</form>`**

This form has the default HTML form behavior of browsing to a new page when the user submits the form. If you want this behavior in React, it just works. But in most cases, it’s convenient to have a JavaScript function that handles the submission of the form and has access to the data that the user entered into the form. The standard way to achieve this is with a technique called “controlled components”.