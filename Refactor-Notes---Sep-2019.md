This page is temporary documentation following this big refactor.  It will take me at least a week or two to port vugu.org over to the new code base (if I can use the opportunity to hack together a prototype URL router I will) and test it and fix what comes up, and update and extend all of the documentation, upgrade the playground, etc.  But this is document is a quick summary in the meanwhile. I've tried to **put the key points in bold** for easy use.

I've tagged the work prior to these changes as v0.1.0 and what follows is on master and can be referenced using the appropriate require line in go.mod (see below).  I will tag this new refactored code as v0.2.0 once the vugu.org docs are updated and a bit more testing has been done.

## Working Example

Here's a new example that includes use of a component.  **Drop these files into a directory and then do the same `go run devserver.go`:**

#### go.mod

```
module example.org/someone/testapp

// FYI: Go build tooling will automatically replace "master" with the latest revision from that branch
require github.com/vugu/vugu master
```

#### root.vugu

```html
<html>
    <head>
        <title>Test page</title>
        <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css">
    </head>
    <body>

        <div class="test-div" id="test_div_id">
            <div>Let's see how this goes:</div>
            <ul>
                <main:DemoLine vg-for="i := 0; i < c.ItemCount; i++" vg-key="i" :Num="i"></main:DemoLine>
            </ul>
            <button @click="c.OnAdd()">Add</button>
        </div>

    </body>
</html>

<style>
#test_div_id { background: #ddd; }
</style>

<script type="application/x-go">

type Root struct {
    ItemCount int `vugu:"data"`
}

func (c *Root) BeforeBuild() {
    if c.ItemCount == 0 {
        c.ItemCount = 5
    }
}

func (c *Root) OnAdd() {
    c.ItemCount++
}

</script>
```

#### demo-line.vugu

```html
<li class="demo-line">
    <strong vg-html="c.Num"></strong> a line is here
</li>

<style>
.demo-line { color: green; }
</style>

<script type="application/x-go">
type DemoLine struct {
    Num int `vugu:"data"`
}
</script>
```

#### devserver.go

```go
// +build ignore

package main

import (
	"log"
	"net/http"
	"os"

	"github.com/vugu/vugu/simplehttp"
)

func main() {
	wd, _ := os.Getwd()
	l := "127.0.0.1:19944"
	log.Printf("Starting HTTP Server at %q", l)
	h := simplehttp.New(wd, true)
	log.Fatal(http.ListenAndServe(l, h))
}
```

## Updates to main_wasm.go

**When updating existing Vugu code, you will need to delete your main_wasm.go and let it regenerate** (or make the needed modifications by hand) in order for to work with the new code base. (If you've hacked on main_wasm.go manually, I suggest you rename it, let Vugu create a new one for you, and then manually merge over your changes.) The updated one isn't terribly different but there are various different function args, the render loop is now in two steps - build and render, and a few other things.

## Components

(The component you are currently on is referenced as `c`, no more Comp and CompData, there's just one struct per component now, so root.go corresponds to `type Root struct` and that's it.)

(Embedding other components is done at compile-time now with the following syntax: ...)

## BeforeBuild Callback

## Modification Tracking

## JS Property Assignment Syntax

## Full HTML Support

## syscall/js Wrapper

## New and Improved DOM Event Handling

- you can put statements directly in an event handler
- EventSummary (and get the other call name) can be used to extract value without using js call

## Go 1.13

This new code requires Go 1.13, there will be no support for prior versions at this time.


## Import Deduplication

Vugu will now automatically remove duplicate import lines, all fancy-like.  (This happens when you import a package in your <script> that the code generator has already imported.)

## Render Pipeline

(any notes)

## Next Steps

Slots and component events have not yet been implemented but the pattern is worked out (see [[Component Related Features Design]]), and I expect these to be implemented in the coming weeks as this new code base stabilizes.
