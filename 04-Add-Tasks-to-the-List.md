# Add Tasks to the List

We need to wire up our form to add items to the task list.

> "If you wish to make an apple pie from scratch, you must first invent the universe."

Listen to your friend Carl Sagan. He's a cool dude.

To setup an event handler on a form, you must first have the form. The [`jQuery` function](http://api.jquery.com/jQuery/), accessible as the `$` function in our app and most others, gets elements from the DOM. It accepts a CSS-style selector and returns all matches<sup id="foot1link">[1](#foot1note)</sup>, much like `document.querySelectorAll`.<sup id="foot2link">[2](#foot2note)</sup>

<small id="foot1"><sup>1</sup> It can also accept a string of HTML and build a DOM element from it! [↩](#foot1link)</small>

<small id="foot2"><sup>2</sup> When jQuery first arrived on the scene, `querySelectorAll` didn't yet exist, and the jQuery 1.x branch continues to support browsers that lack the built-in function. [↩](#foot2link)</small>

jQuery's implementation has a number of differences. Most significant is that what it returns is not simply an array of DOM elements; it's a special array-like collection of jQuery objects that _contain_ the actual DOM elements. Wrapping them in the jQuery object allows us to call an assortment of jQuery functions to traverse and manipulate them. We can also call these functions on the collection itself, and they will be applied to all elements in the collection.



### [[Next: Install Google Chrome|01 Google Chrome]]