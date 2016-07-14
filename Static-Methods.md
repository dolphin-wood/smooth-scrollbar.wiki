## Static methods on `Scrollbar` constructor

- [Scrollbar.init( element, [options] )](#scrollbarinit-element-options-)
- [Scrollbar.initAll( [options] )](#scrollbarinitall-options-)
- [Scrollbar.has( element )](#scrollbarhas-element-)
- [Scrollbar.get( element )](#scrollbarget-element-)
- [Scrollbar.getAll()](#scrollbargetall)
- [Scrollbar.destroy( element, [isRemoval] )](#scrollbardestroy-element-isremoval-)
- [Scrollbar.destroyAll( [isRemoval] )](#scrollbardestroyall-isremoval-)

### Scrollbar.init( element, [options] )

[-> Available options](https://github.com/idiotWu/smooth-scrollbar/wiki/Options-Field)

Init scrollbar on given element, and returns scrollbar instance:

```javascript
const scrollbar = Scrollbar.init(document.body, { speed: 0.75 });
```

### Scrollbar.initAll( [options] )

Automatically init scrollbar on all elements refer to selector `scrollbar, [scrollbar], [data-scrollbar]`, returns an array of scrollbars collection:

```html
<scrollbar> ... </scrollbar>

<article scrollbar> ... </article>

<article data-scrollbar> ... </article>
```

```javascript
Scrollbar.initAll(); // [ SmoothScrollbar, SmoothScrollbar, SmoothScrollbar ]
```

### Scrollbar.has( element )

Check if scrollbar exists on given element:

```javascript
Scrollbar.init(document.body);

Scrollbar.has(document.body); // true
```

### Scrollbar.get( element )

Get scrollbar on the given element, if no scrollbar instance exsits, return `undefined`:

```javascript
const scrollbar = Scrollbar.init(document.body);

Scrollbar.get(document.body) === scrollbar; // true

Scrollbar.get(document.documentElement); // undefined
```

### Scrollbar.getAll()

Return an array that contains all scrollbar instances:

```javascript
Scrollbar.getAll(); // [ SmoothScrollbar, SmoothScrollbar, ... ]

```


### Scrollbar.destroy( element, [isRemoval] )

Remove scrollbar on the given element, same as `scrollbar#destroy()` method.

### Scrollbar.destroyAll( [isRemoval] )

Remove all scrollbar instances.
