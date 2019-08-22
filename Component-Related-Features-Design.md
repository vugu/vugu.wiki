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

In the generated code in root.go this gets turned into a direct reference to create a TopBar struct like so: `childComp := &TopBar{}`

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
* BeforeRendered - you can basically use this to do functionality similar to computed fields (TODO: naming inconsistency?)
* Rendered - after the render pass
* Destroyed - after it's determined a component is no longer being used

Each one is optional, you add it to your component struct if needed, they are not required.  I thought about requiring these and then the code generator could emit empty ones if you don't provide them but I can't think of any advantage, just more hassle to implement with essentially no difference to the component developer.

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

Components need a way to tell each other about things that happen.  Specifically child components need to be able to tell a parent about a change.  These are similar in concept to DOM events like @click, but remember with Vue everything is all JS so these can mix and match DOM and components events - but in Vugu component events should happen entirely in Go and have nothing to do with JS - so the implementation can and should be different.

It is also an interesting point that these events only need a single handler and thus I believe a full blown event system based on the observer pattern is overkill.

Component events can be expressed as struct fields of type `func` with the appropriate signature.  An example:

root.vugu
```html
<div>
    <somepkg:TopBar @ButtonSelected="func(id string){log.Print(id)}"/>
    <!-- or it could just as easily be an existing member func defined on the Root struct - as long as it has the right signature -->
    <somepkg:TopBar @ButtonSelected="c.HandleButtonSelected"/>
</div>
```

This gets generated to:

```go
childComp := &somepkg.TopBar{}
childComp.ButtonSelected = func(id string){log.Print(id)}
// or
childComp.ButtonSelected = c.HandleButtonSelected
```

And the component's event definition is like so:

top-bar.vugu
```html
<div>
    <ul>
        <li @click='c.ButtonSelected("item_a")'>Item A</li>
        <li @click='c.ButtonSelected("item_b")'>Item B</li>
    <li>
</div>

<script type="application/x-go">
type TopBar struct {
    ButtonSelected func(id string)
}
</script>
```

The name of the event matches the field name.  The parameters it use just match in both places or it will fail to compile.  Simple, type-safe, efficient.

You could of course move the click handler to a separate function and/or then check to make sure `ButtonSelected` is non-nil before calling it.

## Slots

Interestingly enough, slots also fit well into the idea of a struct field of type `func`.  This also makes the parameters needed for a slot type-safe.  Example:

root.vugu
```html
<div>
    <somepkg:DataGrid>
        <vg-slot name="TitleSlot">
            <h1>Title Here</h1>
        </vg-slot>
        <vg-slot name="RowSlot" params="item *SomeItem">
            <td :class="item.Something"><span vg-html="item.SomeOtherThing"/></td>
        </vg-slot>
    </somepkg:DataGrid>
</div>
```

Generates to:

```go
childComp := &somepkg.DataGrid{}
childComp.TitleSlot = func() (*vugu.BuildOut, error) {
    // code to generate and return nodes for `<h1>Title Here</h1>` here
}
childComp.RowSlot = func(item *SomeItem) (*vugu.BuildOut, error) {
    // code to generate and return td, etc.
}
```

Notice the `params` on the RowSlot that specify the type of information passed to this slot.  DataGrid would need to be declared with the corresponding fields of the right func type, i.e. `type DataGrid { TitleSlot func() (*vugu.BuildOut, error); RowSlot func(item *SomeItem) (*vugu.BuildOut, error); }`

If only a single slot is needed, a default called "DefaultSlot" could be used without any vg-slot tag - reducing the amount of markup needed for the single-slot case.

```html
<div>
    <somepkg:CompWithOneThing>
        <h1>Title Here</h1>
    </somepkg:CompWithOneThing>
</div>
```

Results in:

```go
childComp := &somepkg.CompWithOneThing{}
childComp.DefaultSlot = func(){...}
```

A component that has a slot will need to specify where and how it is called.  The special tag `<vg-call-slot>` is used for this.  Following the first slot example, the DataGrid would be implemented like so:

```html
<div>
    <table>
        <thead>
            <tr>
                <td>
                    <vg-call-slot name="TitleSlot" args="myItem"/>
                </td>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td vg-for="_, myItem := range c.ItemList">
                    <vg-call-slot name="RowSlot" args="myItem"/>
                </td>
            </tr>
        </tbody>
    </table>
</div>
```

These call then become a pretty direct translation of the data in the above:

```go
vgo, err := c.TitleSlot(myItem)
//...
for _, myItem := range c.ItemList {
    vgo, err := c.RowSlot(myItem)
}
```