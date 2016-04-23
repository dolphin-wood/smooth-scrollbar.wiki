
| parameter | type | default | description |
| :--------: | :--: | :-----: | :---------- |
| speed | Number | 1 | Scrolling speed scale.|
| friction | Number | 10 | Scrolling friction, a percentage value within (1, 100) |
| thumbMinSize | Number | 20 | Minimal size for scrollbar thumb. |
| renderByPixels | Boolean | true | Render scrolling by integer pixels, set to `true` to improve performance. |
| continuousScrolling | Boolean\|String | 'auto' | Whether allow upper scrollable content to continue scrolling when current scrollbar reaches edge. **When set to 'auto', it will be enabled on nested scrollbars, and disabled on first-class scrollbars.** |
| ignoreEvents | Array | [] | A list of events<sup>[1]</sup> names that are ignored, regex rules<sup>[2]</sup> are supported.|

**Confusing with the option field? Try editor tool [here](http://idiotwu.github.io/smooth-scrollbar/)!**

1. All handled events are:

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

2. For example, if you want to ignore all mouse events, your rules maybe `{ ignoreEvents: [/^mouse/] }`