NOTE: For now, this document applies to the refactor on the `component-refactor` branch.

* An Env 

* A 

* A `Renderer` is responsible for synchronizing a virtual DOM with it's target output. `JSRenderer` performs synchronization with the browser DOM.  Where as `StaticHTMLRenderer` will output the virtual DOM as a string for use in "server-side rendering", static website output, etc.