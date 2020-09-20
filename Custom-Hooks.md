**So How Do We Use Hooks**

The easiest way to describe Hooks is to show side-by-side examples of a class component that needs to have access to state and lifecycle methods, and another example where we achieve the same thing with a functional component.

Below I provide a working example similar to those in the ReactJS docs, but one that you can touch and play around with, getting your hands dirty with a StackBlitz demo for each stage of our learning. So let's stop talking and start learning about React Hooks.

**The Benefits of Using Hooks**

Hooks have a lot of benefit to us as developers, and they are going to change the way we write components for the better. They already help us to write clearer and more concise code - it's like we went on a code diet and we lost a lot of weight and we look better and feel better. It brings out our jawline and makes us feel lighter on our toes. It's the one change that works for us. Just look at what React Hooks have done for others!


**Five Important Rules for Hooks**

Before we create our own Hook, let's review a few of the major rules we must always follow.

* Never call Hooks from inside a loop, condition or nested function

* Hooks should sit at the top-level of your component

* Only call Hooks from React functional components

* Never call a Hook from a regular function

* Hooks can call other Hooks