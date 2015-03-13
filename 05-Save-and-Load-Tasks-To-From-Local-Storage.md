# Save and Load Tasks To/From Local Storage

For years, cookies were the only option available to web developers for persisting data on the client side (_i.e._ in the browser). We now have a new standard usually referred to as HTML 5 Local Storage. Strictly speaking, it ended up in a separate specification from HTML 5. Learn all about it in [Dive Into HTML5|http://diveintohtml5.info/storage.html].

For our purposes, Local Storage is incredibly easy to work with. Open up a JavaScript console in your web browser, and inspect the `localStorage` object.

```js
> localStorage
```

You'll find that there's an object there. It is most likely empty (`length: 0`).

Saving data to `localStorage` is as easy as setting a property on an object.

```js
> localStorage.my_data = 'This should persist across page loads.'
```

Retrieving the data is also straightforward.

```js
> localStorage.my_data
```

We can clear `localStorage` with the `clear` function.

```js
> localStorage.clear();
```



### [[Next: Install Google Chrome|01 Google Chrome]]