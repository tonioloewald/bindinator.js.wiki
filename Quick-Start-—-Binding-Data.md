# Quick Start — Binding Data

b8r includes a simple require implementation (but it should work like whatever your favorite commonjs-style require does, so feel free to use that). The simplest non-trivial page that uses b8r would look something like this (omitting web page boilerplate):

**Bind** the **value** of the input:

```
<input data-bind="value=example.greeting">
```

**Bind** the **text** of the paragraph:

```
<p data-bind="text=example.greeting"></p>
```

We need **require**:

```
<script src="b8r/require.js"></script>
<script>
  const b8r = require('b8r/b8r');
```

**Register** an object as 'example':

```
  b8r.register('example', {greeting: 'hello world'});
</script>
```

Note that this is all async-friendly. If you load a component with bound elements, they will receive values from already registered objects, and be automatically bound when additional objects are registered.