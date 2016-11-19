# Quick State -- Binding Events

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