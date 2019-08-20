## Components

Embedding/calling a component:

root.vugu
```html
<div id="root">
    <main:TopBar/>
</div>
```

top-bar.vugu
```html
<div id="top_bar">
    some fancy top bar stuff here
</div>
```

When we write `<main:TopBar/>`, `main` is the package name and `TopBar` is the name of a struct.

In the generated code in root.go this gets turned into a direct reference to create a TopBar stuff like so: `childComp := &TopBar{}`

Since the package name matches the current package its dropped.  We can also reference a component in another package, e.g.:

```html
<div id="root">
    <somepkg:TopBar/>
</div>

<script type="application/x-go">
import "path/to/somepkg"
</script>
```

Corresponds to:

`childComp := &somepkg.TopBar{}`

## Lifecycle Callbacks

Not sure about all the names, but I'm thinking the callback methods are just single event names that you add to a component, i.e.:

```html
<script type="application/x-go">
type Root struct {
    // ...
}

func (c *Root) Created(/* maybe build or render ctx here */) error {
    // do stuff after component is created
    return nil
}
</script>
```

The callbacks I'm thinking of are:

* Created - when it's first made
* Reused - when it's used again instead of being (re)created
* Rendered - after the render pass
* Destroyed - after it's determined a component is no longer being used

## Field Assignment

When you provide an attribute that starts with an upper case letter, it corresponds to an exported field.  The colon prefix syntax can be used for Go expressions or if not then a static string.  E.g. `<somepkg:TopBar :Count='5+5' Text='Blah'>` corresponds to:

```go
childComp := &somepkg.TopBar{}
childComp.Count = 5+5
childComp.Text = "Blah"
```

This makes the field names match exactly in the .vugu file an on the struct and gives type safety to all assignments.

## Attr Map Assignment

The field assignment stuff above is great when you want the type safety, but I know there will be cases where people will need to pass arbitrary attributes that the component then does something separately with later according to custom logic.  I think since Go exported field names will always be upper case, we can use lower case attributes (if any are provided) to correspond to assignment to a special field called `AttrMap` of type `map[string]interface{}`.  Building on our example above `<somepkg:TopBar :Count='5+5' Text='Blah' :anotherfield='true' andanotherfield='sometext'>` corresponds to:

```go
childComp := &somepkg.TopBar{}
childComp.Count = 5+5
childComp.Text = "Blah"
childComp.AttrMap = map[string]interface{} {
    "anotherfield": true,
    "andanotherfield": "sometext",
}
```

This way the author of a component can choose type-safe fields or just allow a big map of arbitrary stuff it parses later.  `TopBar` would have to declare `AttrMap map[string]interface{}` as a field for these arbitrary attributes would fail to compile with a "missing field AttrMap on TopBar struct" compile error.

## Component Events

## Slots

