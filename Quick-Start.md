# Quick Start

## Binding Data

b8r includes a simple require implementation (but it should work like whatever your favorite commonjs-style require does, so feel free to use that). The simplest non-trivial page that uses b8r would look something like this (omitting web page boilerplate):

```
// bind the value of the input
<input data-bind="value=example.greeting">

// bind the text of the paragraph
<p data-bind="text=example.greeting"></p>

<script src="b8r/require.js"></script>
<script>
  const b8r = require('b8r/b8r');

// register an object as 'example'
  b8r.register('example', {greeting: 'hello world'});

</script>
```

Note that this is all async-friendly. If you load a component with bound elements, they will receive values from already registered objects, and be automatically bound when additional objects are registered.

## Binding Events

If you look in the DOM of the page the preceding example creates, you'll discover self-documenting event bindings in the DOM. _Data-binding is just a kind of event binding_.

```
<input data-bind="value=example.greeting">
<p data-bind="text=example.greeting"></p>

// bind to a method in the named object
<button data-event="click:example.reset">I said hello</button>

<script src="b8r/require.js"></script>
<script>
  const b8r = require('b8r/b8r');
  b8r.register('example', {
    greeting: 'hello world',

// add an event to the named object
    reset: () => b8r.setByPath('example', 'greeting', 'hello world');

  });
</script>
```

Here, we explicitly bind the _click_ event of the button to the _reset_ method of the object registered as _example_. The reset method restores the value of example which automatically updates bound elements.

And again, if you look in the DOM you'll see this is all explicit and self-documenting in the DOM with regular debugging tools.

Now, we're not showing this here, but all this is still async-friendly. For example, if you loaded the object that handles the click event asynchronously, and there was a hiccup and it didn't load for a second after the user clicked, it would still receive the event when it loaded.