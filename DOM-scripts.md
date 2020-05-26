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