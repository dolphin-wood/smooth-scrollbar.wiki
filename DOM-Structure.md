This plugin will modify your DOM content by the following steps:

1. add `data-scrollbar` attribute on the container element

2. save container's children elements

3. set `container.innerHTML` to be
    ```html
       <article class="scroll-content"></article>
       <aside class="scrollbar-track scrollbar-track-x">
           <div class="scrollbar-thumb scrollbar-thumb-x"></div>
       </aside>
       <aside class="scrollbar-track scrollbar-track-y">
           <div class="scrollbar-thumb scrollbar-thumb-y"></div>
       </aside>
    ```

4. append container's children into `<article class="scroll-content"></article>`.