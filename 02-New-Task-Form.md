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

Now add some JavaScript to _js/listly.js_.

Create a function called `Listly`, and follow the constructor pattern.

_js/listly.js_
```js
    1 function Listly() {
    2
    3   function Listly() {
    4   }
    5
    6   return Listly;
    7 }
    8 
    9 var listly = new Listly();
```

Throughout the guide, when I refer to `Listly`, I'm referring to the constructor function—that is, the _inner_ `Listly` function. If I need to refer to its container, I'll explicity call it the _outer_ `Listly` function.

In `Listly`, add a `tasks` property to hold our notes. It will hold our notes in a place where they're easily accessed and don't have to be grabbed from the `<ol>` every time. Initialize it as an empty array.

_js/listly.js_
```js
    1 function Listly() {
    2
    3   function Listly() {
>   4     this.tasks = [];
    5   }
    6  
    7   return Listly;
    8 }
    9 
   10 var listly = new Listly();
```

Now add a local variable called `self` and set it `this`, which will be the `Listly` function/object. You'll need a way to access `Listly` from inside closures later, and `self` gives you an easy means to do so.

_js/listly.js_
```js
    1 function Listly() {
    2
    3   function Listly() {
    4     this.tasks = [];
    5
>   6     var self = this;
    7   }
    8  
    9   return Listly;
   10 }
   11 
   12 var listly = new Listly();
```

### [[Next: Listly JavaScript Object|03 Listly JavaScript Object]]