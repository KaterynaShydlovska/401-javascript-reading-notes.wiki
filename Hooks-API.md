
**Composition**	 - composition is a natural pattern of the component model. It’s how we build components from other components, of varying complexity and specialization through props. Depending on how generalized these components are, they can be used in building many other components.

**Children / Child Components**	- all components rendered inside of another component

**Hash Routing** -  A <Router> that uses the hash portion of the URL (i.e. window.location.hash) to keep your UI in sync with the URL.

**Link Routing** - The primary way to allow users to navigate around your application. <Link> will render a fully accessible anchor tag with the proper href.

**Why do we not need more .html pages in a multi-page React app?**

React is using reusable components that are appended to the DOM. When a second page is created on a website, only components related to that page are loaded through the router. the website doesn’t need a second html page.

**If we wanted a component to show up on every page, where would we put it and why?**


We would then component outside the <BrowserRouter/> because we want to app component to render it, not a particular route.

What does props.children contain?

it is used to display whatever you include between the opening and closing tags when invoking a component.

