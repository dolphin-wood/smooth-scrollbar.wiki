Drag events are only exist on desktop devices, [RubaXa/Sortable](https://github.com/RubaXa/Sortable) uses touch event to emulate native DnD.

Here's a hacking snippet to help you work happily with `SmoothScrollbar` and `Sortable`:

```javascript
var sortOpts = {
    scroll: false
};

if ('ontouchstart' in document) {
    // touch screen
    var isDrag = false;

    sortOpts.onStart = function(evt) {
        isDrag = true;
        var dragEvt = document.createEvent('Event');
        dragEvt.initEvent('dragstart', true, true);
        evt.from.dispatchEvent(dragEvt);
    };

    sortOpts.onEnd = function(evt) {
        isDrag = false;
        var dragEvt = document.createEvent('Event');
        dragEvt.initEvent('dragend', true, true);
        evt.from.dispatchEvent(dragEvt);
    };

    window.addEventListener('touchmove', function(evt) {
        if (!isDrag) return;

        var touchList = evt.touches;
        var finger = touchList[touchList.length - 1];

        var dragEvt = document.createEvent('Event');
        dragEvt.initEvent('drag', true, true);
        dragEvt.clientX= finger.clientX;
        dragEvt.clientY = finger.clientY;

        evt.target.dispatchEvent(dragEvt);
    });
}

Sortable.create(targetElem, sortOpts);

```