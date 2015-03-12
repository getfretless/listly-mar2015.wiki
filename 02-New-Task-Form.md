# New Task Form

Inside the "well" `<div>` under the `<h1>`, add an ordered list (`<ol>`) to hold our list of tasks. Include a placeholder task for now.

_index.html_
```html
<ol id="tasks" class="list-group">
  <li class="list-group-item">Task 1</li>
</ol>
```

Give the list an _id_ to distinguish it from any other `<ol>` elements that may show up.

Beneath the list, create a form that can be used to add tasks to our list. Use familiar Bootstrap classes on the form elements. Give the text input an appropriate _name_, and give the form an _id_.

_index.html_
```html
<form role="form" id="new_task" class="form-inline">
  <label>
    <input type="text" name="task_name" class="form-control">
    <input type="submit" value="Add Task" class="btn btn-sm btn-primary">
  </label>
</form>
```

Now let's add some JavaScript to _js/listly.js_.

_js/listly.js_
```js
function Listly() {

  function Listly() {
    this.tasks = [];

    var self = this;
  }
  
  return Listly;
}

var listly = new Listly();
```