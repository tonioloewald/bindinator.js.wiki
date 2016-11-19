# Quick Start

b8r includes a simple require implementation (but it should work like whatever your favorite commonjs-style require does, so feel free to use that). The simplest non-trivial page that uses b8r would look something like this (omitting web page boilerplate):

```
<input data-bind="value=example.greeting">                    // bind the value of the input
<p data-bind="text=example.greeting"></p>                     // bind the text of the paragraph
<script src="b8r/require.js"></script>
<script>
  const b8r = require('b8r/b8r');
  b8r.register('example', {greeting: 'hello world'});         // register an object as 'example'
</script>
```

Note that this is all async-friendly. If you load a component with bound elements, they will receive values from already registered objects, and be automatically bound when additional objects are registered.