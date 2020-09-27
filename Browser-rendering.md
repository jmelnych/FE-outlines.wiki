# Async, defer
The script is loaded and then executed.
Therefore, for interaction with DOM, they used to put it at the end, before closing `body` tag.

## Async
* The script is fetched asynchronously and don't block HTML parsing.
* It will be executed as soon as it's fetched. So, might be somewhere in the middle.
* HTML parsing is paused to execute the script :(

## Defer
* The script is fetched asynchronously and don't block HTML parsing.
* Contrary to `async`, it will wait for `domInteractive event`, which happens after the HTML is loaded.
* So `defer` guarantees, script will be loaded after html DOM.
* Moreover, `defer` guarantees the script sequence.

[read more here](https://flaviocopes.com/javascript-async-defer/)

Parsing and rendering

[read more here]https://hacks.mozilla.org/2017/09/building-the-dom-faster-speculative-parsing-async-defer-and-preload/

Understanding async, defer

[read more here]https://medium.com/@arpitjay099/understanding-async-defer-while-loading-javascript-files-in-html-3df218c7e857