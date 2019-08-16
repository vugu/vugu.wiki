Some notes about the naming conventions for various features becoming available.  This should eventually make it's way into whatever official documentation:

* **Attributes are normally just strings.**  Given `<div id="blah">`, "blah" is just a string.
* **Attribute names preceded with a colon are Go expressions.**  Given `<div :id='"bl"+"ah"'>`, `"bl"+"ah"` is a Go expression.
* **Attributes beginning with `vg-` contain Go code, per their function.**  E.g. `vg-html` is an expression that gets `fmt.Sprint`ed, `vg-for` contains the loop of a for statement, and `vg-if` contains the condition of an if statement.
