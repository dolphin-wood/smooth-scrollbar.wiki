Drag events are only exist on desktop devices, [RubaXa/Sortable](https://github.com/RubaXa/Sortable) uses touch event to emulate native DnD. So the point is that you should tell document you are doing a DnD.

Here's a hacking snippet to help you work happily with `SmoothScrollbar` and `Sortable`:

```javascript
const sortOpts = {
    scroll: false, // prevent default scrolling
    dragoverBubble: true // enable event propagation
};

if ('ontouchstart' in document) {
    // touch screen
    sortOpts.onStart = (evt) => {
        const dragEvt = document.createEvent('Event');
        dragEvt.initEvent('dragstart', true, true);
        evt.from.dispatchEvent(dragEvt);
    };
}

Sortable.create(targetElem, sortOpts);
```