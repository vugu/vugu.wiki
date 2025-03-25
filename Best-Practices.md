# Best Practices

This is list of best practices when using `vugu`. These practices have their root in the refactoring of the `wasm-test-suite`, the
creation of the `examples` and from production use.

*Note: This document should be considered a draft. The intention is that these recommendations will eventually be moved to the [vugu.org](https://vugu.org) website.*

## Build using Go directly and don't use the `devserver`

We recommend that you build your `vugu` application using the `go` toolchain directly, and not via the `vgrun devserver.go` command. The necessary steps are documented in the
[wiki](https://github.com/vugu/vugu/wiki/Building-With-Go-and-Deploying-with-nginx).

The `vgrun` command itself is unnecessary (and my be removed in the future - see [Issue #340](https://github.com/vugu/vugu/issues/340)). The `vugu` package that this approch depends upon is under threat or removal
or moving new a new repo, see [Issues #281](https://github.com/vugu/vugu/issues/281).

Once you understand the build process, you can then integrate it into your projects build process, using your preferred build tool.

## Testing a `vugu` application

Please see the separate [testing page](https://github.com/vugu/vugu/wiki/Testing) for advice.

## Don't use `<script type="application/x-go">` script tags

Although `vugu` allows you to put your components, and other Go code, under `<script type="application/x-go">` tags in the `*.vugu` file. We recommend that you do not do this.
Instead the Go code that relates to a component should be placed in its own `*.go` file.

See also [Issue 271](https://github.com/vugu/vugu/issues/271).

The [`simple`](https://github.com/vugu-examples/simple) shows an example of this:

```html
<div>
    <main role="main" class="container text-center">

        <div class="mt-5">
            <h1>Welcome to Vugu</h1>
            <p class="lead">This page is being rendered via 
                <a @click='event.PreventDefault();c.ShowWasm=!c.ShowWasm' href="https://webassembly.org/">WebAssembly</a>,
                written in
                <a @click='event.PreventDefault();c.ShowGo=!c.ShowGo' href="https://golang.org/">Go</a>
                using
                <a @click='event.PreventDefault();c.ShowVugu=!c.ShowVugu' href="https://vugu.org/">Vugu</a>.
            </p>

            <div vg-if='c.ShowWasm' class="alert alert-primary" role="alert">
                <strong>WebAssembly</strong> (abbreviated Wasm) is a binary instruction format.
                It is designed as a portable target for compilation of high-level languages like Go/C/C++/Rust, 
                enabling deployment on the web for client and server applications.
                <a target="_blank" href="https://webassembly.org/">Read more at webassembly.org &raquo;</a>
            </div>

            <div vg-if='c.ShowGo' class="alert alert-primary" role="alert">
                <strong>Go</strong> is an open source programming language that makes it easy to build simple, reliable, and efficient software.
                <a target="_blank" href="https://golang.org/">Read more at golang.org &raquo;</a>
            </div>

            <div vg-if='c.ShowVugu' class="alert alert-primary" role="alert">
                <strong>Vugu</strong> is a modern web UI library for Go+WebAssembly.
                It is written in pure Go, works well in most modern browsers and supports 
                <span vg-if='time.Now().Year()==2020'>most</span> features one would expect from
                a web framework.  It also makes a point of attempting to apply best practices 
                from Go to web application UI development and prefers idiomatic solutions over
                techniques that follow patterns from JavaScript wherever possible.
                <a target="_blank" href="https://vugu.org/">Read more at vugu.org &raquo;</a>
            </div>
        </div>
    </main>
</div>

<script type="application/x-go">

import "time"

type Root struct {
    ShowWasm bool `vugu:"data"`
    ShowGo bool   `vugu:"data"`
    ShowVugu bool `vugu:"data"`
}
    
</script>
```

We now recommend that this is split into a a `root.vugu` and a `root.go` file.
The `root.vugu` would contain:

```html
<div>
    <main role="main" class="container text-center">

        <div class="mt-5">
            <h1>Welcome to Vugu</h1>
            <p class="lead">This page is being rendered via 
                <a @click='event.PreventDefault();c.ShowWasm=!c.ShowWasm' href="https://webassembly.org/">WebAssembly</a>,
                written in
                <a @click='event.PreventDefault();c.ShowGo=!c.ShowGo' href="https://golang.org/">Go</a>
                using
                <a @click='event.PreventDefault();c.ShowVugu=!c.ShowVugu' href="https://vugu.org/">Vugu</a>.
            </p>

            <div vg-if='c.ShowWasm' class="alert alert-primary" role="alert">
                <strong>WebAssembly</strong> (abbreviated Wasm) is a binary instruction format.
                It is designed as a portable target for compilation of high-level languages like Go/C/C++/Rust, 
                enabling deployment on the web for client and server applications.
                <a target="_blank" href="https://webassembly.org/">Read more at webassembly.org &raquo;</a>
            </div>

            <div vg-if='c.ShowGo' class="alert alert-primary" role="alert">
                <strong>Go</strong> is an open source programming language that makes it easy to build simple, reliable, and efficient software.
                <a target="_blank" href="https://golang.org/">Read more at golang.org &raquo;</a>
            </div>

            <div vg-if='c.ShowVugu' class="alert alert-primary" role="alert">
                <strong>Vugu</strong> is a modern web UI library for Go+WebAssembly.
                It is written in pure Go, works well in most modern browsers and supports 
                <span vg-if='time.Now().Year()==2020'>most</span> features one would expect from
                a web framework.  It also makes a point of attempting to apply best practices 
                from Go to web application UI development and prefers idiomatic solutions over
                techniques that follow patterns from JavaScript wherever possible.
                <a target="_blank" href="https://vugu.org/">Read more at vugu.org &raquo;</a>
            </div>
        </div>
    </main>
</div>
```

and the `root.go` would then contain

```go
package main

import "time"

type Root struct {
    ShowWasm bool `vugu:"data"`
    ShowGo bool   `vugu:"data"`
    ShowVugu bool `vugu:"data"`
}
```

## Don't call the standard library or 3rd party packages from `*.vugu` files

The simple example also demonstrates a second problem, it calls a function in a Go standard library package directly from the `*.vugu` file.
The relevant part from the `root.vugu` from the [`simple`](https://github.com/vugu-examples/simple) is:

```html
                It is written in pure Go, works well in most modern browsers and supports 
                <span vg-if='time.Now().Year()==2020'>most</span> features one would expect from
                a web framework.  It also makes a point of attempting to apply best practices 

<!-- which leads to this in the bottom of the file -->
 <script type="application/x-go">

// this import line is essential. The HTML above references the `time.Now()` function.
// Leave it out and the build will fail with something like this:
// ./root_gen.go:184:10: undefined: time
import "time" // <-- this line is now essential. Leave it out and the `root.vugu` won't compile.

type Root struct {
    // removed for clarity
}
    
</script>
```

The problem here is that it is __very__ easy to leave the import out.

There is a better solution, which is to move the logic to the components `*.go` file and call it from there.

## Do lean on components and don't put Go code in the `*.vugu` files

Just because you can put pretty much any Go code in between single quotes for an attribute value doesn't mean you should.

You will have cleaner easier to maintain code in you completely separate the display logic from the component logic.
The display logic in the `*.vugu` file should only call the exported functions of the component in the `*.go` file and (ideally) nothing else.

If we follow this principle the [`simple`](https://github.com/vugu-examples/simple) would be rewritten like this:

```html
<div>
    <main role="main" class="container text-center">

        <div class="mt-5">
            <h1>Welcome to Vugu</h1>
            <p class="lead">This page is being rendered via 
                <a @click='ClickedWasm(event)' href="https://webassembly.org/">WebAssembly</a>,
                written in
                <a @click='ClickedGo(event)' href="https://golang.org/">Go</a>
                using
                <a @click=''ClickedVugu(event)'' href="https://vugu.org/">Vugu</a>.
            </p>

            <div vg-if='c.ShowWasm()' class="alert alert-primary" role="alert">
                <strong>WebAssembly</strong> (abbreviated Wasm) is a binary instruction format.
                It is designed as a portable target for compilation of high-level languages like Go/C/C++/Rust, 
                enabling deployment on the web for client and server applications.
                <a target="_blank" href="https://webassembly.org/">Read more at webassembly.org &raquo;</a>
            </div>

            <div vg-if='c.ShowGo()' class="alert alert-primary" role="alert">
                <strong>Go</strong> is an open source programming language that makes it easy to build simple, reliable, and efficient software.
                <a target="_blank" href="https://golang.org/">Read more at golang.org &raquo;</a>
            </div>

            <div vg-if='c.ShowVugu()' class="alert alert-primary" role="alert">
                <strong>Vugu</strong> is a modern web UI library for Go+WebAssembly.
                It is written in pure Go, works well in most modern browsers and supports 
                <span vg-if='c.Post2020()'>most</span> features one would expect from
                a web framework.  It also makes a point of attempting to apply best practices 
                from Go to web application UI development and prefers idiomatic solutions over
                techniques that follow patterns from JavaScript wherever possible.
                <a target="_blank" href="https://vugu.org/">Read more at vugu.org &raquo;</a>
            </div>

        </div>

    </main>
</div>
```

and the `root.go` would then contain

```go
package main

import "time"

type Root struct {
    showWasm bool
    showGo bool
    showVugu bool
}


func (c *Root) ClickedWasm(e vugu.DOMEvent) {
    e.PreventDefault()
    c.flipWasm()
}

func (c *Root) ShowWasm() {
    return c.showWasm
}

func (c *Root) flipWasm() {
    c.showWasm=!c.showWasm
}


func (c *Root) ClickedGo(e vugu.DOMEvent) {
    e.PreventDefault()
    c.flipGo()
}

func (c *Root) ShowGo() {
    return c.showGo
}

func (c *Root) flipGo() {
    c.showGo=!c.showGo
}


func (c *Root) ClickedVugu(e vugu.DOMEvent) {
    e.PreventDefault()
    c.flipVugu()
}

func (c *Root) ShowVugu() {
    return c.showVugu
}

func (c *Root) flipVugu() {
    c.showVugu=!c.showVugu
}


func (c *Root) Post2020() bool {
    return time.Now().Year()==2020
}

```

The refactoring also removes the public fields of the `Root` struct and places then behind "Getter" functions. This would simply any later refactoring if the field names changed because they are now only referenced from the `*.go` code.

The `Root` struct is also no testable using standard `go test` techniques.

Yes, this is more code and more "work" but the code is now easier to read - the intent expressed by the `*.vugu` file is clear - easier to test, easier to maintain and easier to refactor.

## Do use separate components

The `Post2020` function in the previous `Root` struct doesn't have any clear relation to anything esle in the `Root` struct. So its better to remove it pull it out into its own self contained component.

This leads to the creation of the new `year.vugu` and `year.go` files.

```html
<span vg-if='c.Post2020()'>most</span> <!-- here "c" is a "Year" component -->
```

```go
package main

import "time"


type Year struct {}

func (c *Year) Post2020() bool {
    return time.Now().Year()==2020
}
```

The `root.vugu` can then be updated to reference the new `main:Year` component like this:

```html
<!-- truncated -->
            <div vg-if='c.ShowVugu()' class="alert alert-primary" role="alert">
                <strong>Vugu</strong> is a modern web UI library for Go+WebAssembly.
                It is written in pure Go, works well in most modern browsers and supports 
                <main:Year></main:year> features one would expect from
                a web framework.  It also makes a point of attempting to apply best practices 
                from Go to web application UI development and prefers idiomatic solutions over
                techniques that follow patterns from JavaScript wherever possible.
                <a target="_blank" href="https://vugu.org/">Read more at vugu.org &raquo;</a>
            </div>
<!-- truncated -->
```

And the function `Post2020`

```go
import "time" // this can also be removed

func (c *Root) Post2020() bool {
    return time.Now().Year()==2020
}

```

cam also be removed from the `root.go` file.
