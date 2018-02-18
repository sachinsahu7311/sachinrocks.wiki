https://codeplanet.io/preventdefault-vs-stoppropagation-vs-stopimmediatepropagation/
# Event.preventDefault
Stop the default action of an element from happening.like right click(contextmenu) or stop hyper link
* Cancel the Event Without Stopping further propagation of an event
* Stop some event without effecting a bubbling.


# Event.stopPropagation
event.stopPropagation will prevent handlers on parent elements from running.
Means the Event not goes to bubble up.Stop bubbling


# Event.stopImmediatePropagation
Calling event.stopImmediatePropagation will also prevent other handlers on the same element from running.
The Method stop the rest of the event handler from being executed.
the methos also stop the event from bubbling up the dom tree.

# Return False
Return False calling both e.preventDefalt and e.stopPropagation





