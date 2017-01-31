## Instance methods and properties

An `instance` is what you get from `Scrollbar.init()` method:

```js
const instance = Scrollbar.init(elem)
```

### Properties

- [instance#targets](#instancetargets)
- [instance#offset](#instanceoffset)
- [instance#limit](#instancelimit)
- [instance#scrollTop](#instancescrolltop)
- [instance#scrollLeft](#instancescrollleft)

#### instance#targets

A read-only object:

```javascript
{
    container,
    content,
    xAxis: {
        track,
        thumb
    },
    yAxis: {
        track,
        thumb
    }
}

```

#### instance#offset

Current scrolling offset:

```javascript
{
    x,
    y
}
```

#### instance#limit

Max scrolling offset:

```javascript
{
    x,
    y
}
```

#### instance#scrollTop

Alias for `instance#offset.y`


#### instance#scrollLeft

Alias for `instance#offset.x`


### Methods

- [instance#update( [async] )](#instanceupdate-async-)
- [instance#getSize()](#instancegetsize)
- [instance#setPosition( x, y, [withoutCallbacks] )](#instancesetposition-x-y-withoutcallbacks-)
- [instance#scrollTo( x, y, [duration], [callback] )](#instancescrollto-x-y-duration-callback-)
- [instance#scrollIntoView( elem, [options] )](#instancescrollintoview-elem-options-)
- [instance#isVisible( elem )](#instanceisvisible-elem-)
- [instance#addListener( fn )](#instanceaddlistener-fn-)
- [instance#removeListener( fn )](#instanceremovelistener-fn-)
- [instance#unregisterEvents( regex [, regex [,...regex] ] )](#instanceunregisterevents-regex--regex-regex--)
- [instance#registerEvents( regex [, regex [,...regex] ] )](#instanceregisterevents-regex--regex-regex--)
- [instance#infiniteScroll( callback, [threshold] )](#instanceinfinitescroll-callback-threshold-)
- [instance#clearMovement()](#clearMovement)
- [instance#stop()](#stop)
- [instance#destroy( [isRemoval] )](#instancedestroy-isremoval-)
- [instance#getContentElem()](#instancegetcontentelem)
- [instance#showTrack( [direction] )](#instanceshowtrack-direction-)
- [instance#hideTrack( [direction] )](#instancehidetrack-direction-)


#### instance#update( [async] )

Scrollbars are automatically updated with **100ms** debounce (or `childList` changes if `MutationObserver` is supported). You can call `instance#update()` to force an update, this will be useful when you modified contents inside scrollbar:

```javascript
// insert some content to scrollbar instance...

// force an update
instance.update();
```

By default, updating will operate *synchronously*, set `async` to `true` to update asynchronously (in next frame).

#### instance#getSize()

Return the size of scrollbar container and scroll content, it may be something like this:

```javascript
{
    container: {
        width: 600,
        height: 400
    },
    content: {
        width: 1000,
        height: 3000
    }
}
```


#### instance#setPosition( x, y, [withoutCallbacks] )

Like `window.scrollTo()`, scroll content will be set to the given position immediately. Set `withoutCallbacks` to `true` to disable callback functions temporarily.

#### instance#scrollTo( x, y, [duration], [callback] )

Scroll to given position with easing, callback will be invoked with instance after scrolling:

```javascript
instance.scrollTo(100, 100, 300, (scrollbar) => {
    // ...
});
```

#### instance#scrollIntoView( elem, [options] )

Scroll target element into visible area of scrollbar, like DOM method `element.scrollIntoView()`. This will be helpful when you want to create some anchors. Following options are supported:

| parameter | type | default | description |
| :-------: | :--: | :-----: | :---------- |
| offsetTop | Number | 0 | scrolling stop offset to top edge of container |
| offsetLeft | Number | 0 | scrolling stop offset to left edge of container |
| onlyScrollIfNeeded | Boolean | false | whether to scroll container when target element is visible |

#### instance#isVisible( elem )

Check if an element is visible in the current view area.

#### instance#addListener( fn )

Register scrolling listener to scrollbar instance, callbacks will be invoked in every small scrolling.

A `status object` is passed through callback with following properties:

```javascript
{
    direction: {
        // scrolling direction
        x: 'none' | 'right' | 'left',
        y: 'none' | 'up' | 'down'
    },
    offset: {
        // scroll offset
        x: 100,
        y: 0
    },
    limit: {
        // max scroll distance(px)
        x: 1000,
        y: 200
    }
}
```

**Be careful not to add time-consuming listeners that will slow down scrolling.**

#### instance#removeListener( fn )

Remove the given listeneer from listeners collection, like `Element.removeEventListener()`.

#### instance#infiniteScroll( callback, [threshold] )

This is another useful method when you want to make infinite scrolling. Callbacks will be invoked with `status object` when you scrolling down over a threshold. 

The default threshold is 50(px) to bottom edge.

```javascript
instance.infiniteScroll((status) => {
    // ...
}, 100);
```

#### instance#unregisterEvents( regex [, regex [,...regex] ] )

Remove DOM event handlers that match regex rules, use it like:

```javascript
instance.unregisterEvents(/touch/, /key/);
```

All handled events are:

 - blur
 - click
 - dragend
 - dragover
 - dragstart
 - focus
 - keydown
 - mousedown
 - mousemove
 - mouseup
 - resize
 - scroll
 - selectstart
 - touchend
 - touchmove
 - touchstart
 - wheel 

#### instance#registerEvents( regex [, regex [,...regex] ] )

Recover events that are unregistered.

#### instance#clearMovement()

Clear all movements and stop scrollbar immediately, will be useful when you want to stop scrollbar and set it to another position.

#### instance#stop()

Alias for `#clearMovement()` method.

#### instance#destroy( [isRemoval] )

Remove this scrollbar instance:

Before:

```html
<section data-scrollbar style="overflow: hidden">
    <article class="scroll-content">
        ...
    </article>

    <aside class="scrollbar-track scrollbar-track-x">
        <div class="scrollbar-thumb scrollbar-thumb-x"></div>
    </aside>
    <aside class="scrollbar-track scrollbar-track-y">
        <div class="scrollbar-thumb scrollbar-thumb-y"></div>
    </aside>
</section>
```

After:

```html
<section data-scrollbar>
    ...
</section>
```

If `isRemoval` is set to true (i.e. elements will be unmounted from DOM), DOM structure will **stay what it is**, no replacement will happen.

#### instance#getContentElem()

Get content element of the scrollbar, which contains all of your contents within scrollbar. In other words, all contents that you've put them into target element will be moved here after you initialized the scrollbar.

```javascript
instance.getContentElem(); // <article class="scroll-content"> ... </article>
```

#### instance#showTrack( [direction] )

Show scrollbar track, you can choose whether 'x' or 'y' or 'both', default is 'both' which will show tracks both on x-axis and y-axis.

#### instance#hideTrack( [direction] )

Like `showTrack` method, but for hiding the track on specified direction.