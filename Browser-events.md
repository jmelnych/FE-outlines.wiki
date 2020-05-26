# Bubbling
```
<form onclick="alert('form')">FORM
  <div onclick="alert('div')">DIV
    <p onclick="alert('p')">P</p>
  </div>
</form>

```

Bubbling - when event occurs, it triggers all outer
events of parents.

To prevent it, use StopPropagation.

Almost all events bubble.
Focus does not bubble.

# Capturing
With capturing, the event is first captured by the outermost element and propagated to the inner elements.
```document.addEventListener(event, function, useCapture)```
default - false
