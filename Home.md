# Welcome to the bindinator.js wiki!

## Core Concepts

Bindinator (or **b8r**) is a small Javascript library designed to empower "vanilla" js development. Its goal is simply to make it easier to write solid, performant, maintainable, scalable web front-end code without taking on the trappings of increasingly enterprisey Javascript frameworks such as transpiling, build cycles, pseudo-languages, custom debugging tools, and so on.

Make changes, refresh, and go.

b8r provides the following functionality:

* flexible two-way data binding to vanilla javascript objects
* flexible, lightweight event-binding with no magic, action-at-a-distance, virtual DOM, etc.
* a simple, versatile mechanism for implementing models and controllers
* reusable components that work like small web pages but live in a private execution context
* late binding, lazy binding, out-of-order binding

b8r is:

* **Really just Javascript**. Other frameworks say they're "just javascript" and then require you to use a templating language and a transpiler. Not b8r.
* **Really just HTML**. b8r does not suck the DOM out of the page and parse it every time a variable changes. b8r does not create a virtual database of DOM state which it needs to sync-to-and-fro.