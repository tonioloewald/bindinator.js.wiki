To use bindinator in your project, either use the dist version (which currently makes b8r a global) or use the version in `./source` and do something like:

    const b8r = require('./path/to/b8r.js');

First you might like to try binding some data to the DOM. Something like this:

    <input data-bind="value=app.message">
    <script>
        const b8r = require('./path/to/b8r.js');
        b8r.register('app', {message: 'hello world'});
    </script>

So far, meh, right? OK let's make it a *little* more interesting:

    <input data-bind="value=app.message">
    <p data-bind="text=app.message"></p>
    <script>
        const b8r = require('./path/to/b8r.js');
        b8r.register('app', {message: 'hello world'});
    </script>

Now, try editing the text in the input.

Let's try something a little more visually interesting:

    <input type="color" data-bind="value=app.color">
    <p data-bind="style(color)=app.color">Hello there!</p>
    <script>
        const b8r = require('./path/to/b8r.js');
        b8r.register('app', {color: '#00ff00'});
    </script>

OK that's been slow and boring. Let's try handling events and arrays:

    <p data-list="app.messages" data-bind="text=.text;style(color)=.color"></p>
    <input type="color" data-bind="value=app.composer.color">
    <input 
        data-bind="value=app.composer.text;style(color)=app.composer.color" 
        data-event="keydown(Enter):app.send"
    >
    <script>
        const b8r = require('./path/to/b8r.js');

        function send(){
            const message = Object.assign({}, b8r.getByPath('app', 'composer'));
            b8r.pushByPath('app', 'messages', message);
            b8r.setByPath('app', 'composer.text', '');
        }

        b8r.register('app', {
            messages: [],
            composer: {text: 'hello there!', color: '#008800'},
            send
        });
    </script>

OK that was a bunch of new stuff: we've put multiple bindings on a single element, we've shown how you can explicitly set values by path and have everything update as expected, and this is literally in about a dozen lines of generously white-spaced markup and code. And we're about 3/4 of the way to implementing your typical TO DO list example.

## To Do List

So, without further ado, let's do a todo list. To make it interesting, it has some neat added functionality such as sorting its items into priority order (including putting done items at the bottom of the list), and deleting items properly.

    <div data-list="app.todolist">
        <input 
            type="checkbox" 
            data-bind="checked=.done" 
            data-event="change:app.prioritySort"
        >
        <input data-bind="value=.text">
        <select 
            data-bind="value=.priority" 
            data-event="change:app.prioritySort"
        >
            <option value="1">Important!</option>
            <option value="2">Normal</option>
            <option value="3">Low</option>
        </select>
        <button data-event="click:app.remove">&times;</button>
    </div>
    <select data-bind="value=app.composer.priority">
        <option value="1">Important!</option>
        <option value="2">Normal</option>
        <option value="3">Low</option>
    </select>
    <input 
        data-bind="value=app.composer.text" 
        data-event="keydown(Enter):app.addItem"
    >
    <script>
        function comparePriority(a, b) {
            return (a.done ? a.priority + 3 : a.priority) - (b.done ? b.priority + 3 : b.priority);
        }

        function prioritySort (evt) {
            setTimeout(() => {
                b8r.getByPath('app', 'todolist').sort(comparePriority);
                b8r.touchByPath('app', 'todolist');
            })
        }

        function addItem(){
            const item = Object.assign({done: false}, b8r.getByPath('app', 'composer'));
            b8r.pushByPath('app', 'todolist', item, list => list.sort(comparePriority));
            b8r.setByPath('app', 'composer.text', '');
        }

        b8r.register('app', {
            todolist: [],
            composer: {text: '', priority: 2},
            addItem,
            prioritySort,
            remove: evt => b8r.removeListInstance(evt.target)
        });
    </script>

