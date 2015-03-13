# `Listly` JavaScript Object

Now add some JavaScript to _js/listly.js_.

Create a function called `Listly`, following the constructor pattern, and remember to immediately invoke the outer function.

Instantiate an object from `Listly` at the bottom of the script using `new`.

_js/listly.js_
```js
    1 var Listly = Listly() {
    2
    3   function Listly() {
    4   }
    5
    6   return Listly;
    7 }();
    8 
    9 var listly = new Listly();
```

Throughout the guide, when I refer to `Listly`, I'm referring to the constructor function—that is, the _inner_ `Listly` function defined on line `3` above. If I need to refer to its container, defined on line `1`, I'll explicitly call it the _outer_ `Listly` function.

In `Listly`, add a `tasks` property to hold our notes. Initialize it as an empty array.

_js/listly.js_
```js
    1 var Listly = Listly() {
    2
    3   function Listly() {
>   4     this.tasks = [];
    5   }
    6  
    7   return Listly;
    8 }();
    9 
   10 var listly = new Listly();
```

Now add a local variable called `self` and set it `this`, which will be the `Listly` function/object. You'll need a way to access `Listly` from inside closures later, and `self` gives you an easy means to do so. In fact, assign `self` before assigning the `tasks` property, and use `self` in place of `this` in `this.tasks`.

_js/listly.js_
```js
    1 var Listly = Listly() {
    2
    3   function Listly() {
>   4     var self = this;
>   5
>   6     self.tasks = [];
    7   }
    8  
    9   return Listly;
   10 }();
   11 
   12 var listly = new Listly();
```

### [[Next: Add Tasks to the List|04 Add Tasks to the List]]