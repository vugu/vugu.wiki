Some notes about the naming conventions for various features becoming available.  This should eventually make it's way into whatever official documentation:

* Attributes are normally just strings.  Given `<div id="blah">`, "blah" is just a string.
* Attribute names preceded with a colon are Go expressions.  Given `<div :id='"bl"+"ah"'>`, `"bl"+"ah"` is a Go expression.
* `:prop`