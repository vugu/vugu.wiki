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

When you pass a 

## Attr Map Assignment

## Component Events

## Slots

