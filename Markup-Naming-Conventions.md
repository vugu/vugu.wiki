Some notes about the naming conventions for various features becoming available.  This should eventually make it's way into whatever official documentation:

* **Attributes (with no prefix character) are just strings.**  Given `<div id="blah">`, "blah" is just a string.
* **Attribute names preceded with a colon are Go expressions.**  Given `<div :id='"bl"+"ah"'>`, `"bl"+"ah"` is a Go expression.
* **Attributes beginning with `vg-` contain Go code, according to their named purpose.**  E.g. `vg-html` is an expression that gets `fmt.Sprint`ed, `vg-for` contains the loop of a for statement, and `vg-if` contains the condition of an if statement.
* **Component references contain a colon in the element name** in the form of `pkg:Component`.  E.g. `<somepkg:SomeComp>` corresponds to a struct named `SomeComp` in a package imported as "somepkg".
* **Attribute names that start with an upper case letter correspond to Go struct field names.**  It seems a happy coincidence that modern HTML documents almost always do (and always can) use lower case attribute names.  This leaves attribute names that start with an upper case letter to have the meaning of corresponding to a (exported) Go struct field name.  E.g. given `<somepkg:SomeComp :FieldA="1" FieldB="blah">`, `FieldA` and `FieldB` are struct fields on `SomeComp`, but notice the colon and so these correspond to `someCompInst.FieldA = 1` and `someCompInst.FieldB = "blah"`
* **Lower case attributes on components are dynamic** (specifically how TBD)

TODO: Events and slots and how the function signatures work.  But they are basically just fields of type func