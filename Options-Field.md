
| parameter | type | default | description |
| :--------: | :--: | :-----: | :----------: |
| speed | Number | 1 | Scrolling speed scale.|
| friction | Number | 10 | Scrolling friction, a percentage value within (1, 100) |
| thumbMinWidth | Number | 20 | Minimal size for horizontal thumb. |
| thumbMinHeight | Number | 20 | Minimal size for vertical thumb. |
| continuousScrolling | Boolean | false | Whether allow upper scrollable content to continue scrolling when current scrollbar reaches edge. |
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