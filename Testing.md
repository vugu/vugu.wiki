# Testing a `vugu` application

The testing of a `vugu` application can be split into two parts.

The testing of the individual components and the testing of the application as a whole.

This guide covers how the `vugu` project tests applications as a whole, and only briefly mentions testing of the
individual components.

## Testing the individual `vugu` components

`vugu` components are written in Go. As such they can be tested using the normal Go testing approaches.

Testing `vugu` components will however be easier if the `vugu` application follows the [MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) design pattern.

In this case the `vugu` component would be considered the "View". The "Controller" and "Model" components should
therefore be developed without using any of the `vugu` packages. The "View" then delegates to the "Controller" to
make changes to the "Model" based on the UI events e.g. button clicks. The "View" then reads the new state from the
"Model" for display.

This approach clearly does not test that the "View" itself had updated the HTML page in the expected way.
Testing the "View" requires executing the `wasm` file that contains the `vugu` application.

## Testing a whole `vugu` application

As noted above testing a whole `vugu` application including each "View" component requires executing the `wasm` file
that contains the application.

This execution *must* take place in a browser because the `vugu` application will manipulate the DOM to update the
page, before the browser renders the resulting updated page.

Testing a complete `vugu` application is now more complex. A simple `go test` will be insufficient because we now need to create an environment where the test can be executed. As a minimum this environment needs to contain:

* A Go test file contained the test
* A browser of some sort to execute the `wasm` file
* A web sever to serve the `wasm` and any `html` or `js` files to the browser.

In addition to these you will also need any databases or message queue's etc. that you application might depend upon.
These will vary for each application and could be mocked.

## How the `vugu` project tests itself

The `vcugu` project has the same problem. The project contains a set of tests (strictly Go modules, that include tests)
under the `wasm-test-suite` directory.

Each module is a very simple application that as to be executed. Each test interrogates the DOM in a browser to
determine if the DOM has been updated in the way we expected.

In order to create the environment we need for these tests we use Docker containers and networking. The environment
consists of:

* A docker container running a web server, in this case `nginx`
* A headless chrome browser, in this case a slimmed down version of a headless Chrome browser
* A private network between these containers called `vugu-net`. `vugu-net` also adds an implicit DNS service for each host on the network.

The actual Go test can then connect to the headless browser containers and ask it to fetch the `wasm` file from the
`nginx` web server.

*Note: this whole environment runs on the local machine or the CI/CD runner.*

Schematically the environment looks like this:

![The vugu app being served from the nginx container](images/testing/vugu-testing-containers.svg)

Where:

* the containers (and the private DNS service provided by Docker) are in blue
* the Go test executable that runs locally is in yellow

## How the test controls the browser

The test uses the [chromedp](https://pkg.go.dev/github.com/chromedp/chromedp) package to control a headless chrome browser.
`chromepd` is a wrapper around the [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/)
which allows the DOM to be examined, and events to be sent to the browser.

A typical test then works like this.

First we use the `github.com/vugu/vugu/testing/chromedp` package to connect to the headless Chrome browser
running inside the `vugu-chromedp` container. The `vugu/testing/chromedp` package does all of the heavy lifting for us.

A simple example of this comes from [test-002-click](https://github.com/vugu/vugu/tree/master/wasm-test-suite/test-002-click) example.
In it we connect to the `chromedp` container like this:

```go
package main

import (
 "log"
 "testing"

 "github.com/chromedp/chromedp"
 chromedpHelper "github.com/vugu/vugu/testing/chromedp"
)

func Test002Click(t *testing.T) {
  // ...
  ctx, cancel := chromedpHelper.MustChromeCtx()
  defer cancel()
  // ...
}
  ```

Secondly we tell the browser where to navigate to. This HTTP request will be made by the browser running in the `chromedp` container.
This is where the Docker private network and DNS service come into play.

The test tells the browser to navigate to `http://vugu-nginx/test-002-click` using the `chromedp` package.
The test connects to the `/test-002-click` path only because the `nginx` container has a mounted volume that is the
parent directory of the test, that contains all of the test cases. This isn't critical. You can mount just this tests
directory if you wish.
The critical point is to use the correct host name for the `nginx` container.

The `chromedp` container then knows how to resolve `vugu-nginx` host name to the `vugu-nginx` container and connects to port 80 which the container exposes.

Lastly, once connected the test can then use `chromedp` to wait on the page to load, check the presence of elements, click on buttons etc.

In this case the test checks that before the button is clicked the word "success" is not on the page. That the word "success" appears once the button is clicked, but disappears when it is clicked again.

The whole sequence looks something like this:

```go
func Test002Click(t *testing.T) {
  // ...
  // connect to the headless chrome in the chromedp container
  ctx, cancel := chromedpHelper.MustChromeCtx()
  defer cancel()

  pkgName = "test-002-click"
  url := "http://vugu-nginx/" + pkgName
  // this string we want to retrieve from the web page
  // this should be the word "success"
  var text string
  // navigate to the url, and then perform the test.
  chromedpHelper.Must(chromedp.Run(ctx,
    chromedp.Navigate(url),
    chromedp.WaitVisible("#testdiv"), // wait until the page loads
    chromedp.WaitNotPresent("#success"), // check "success" is not in the page
    chromedp.Click("#run1"), // click the "run1" button
    chromedp.InnerHTML("#success", &text), // try to extract the word from the element
    chromedp.Click("#run1"), // click the "run1" button again
    chromedp.WaitNotPresent("#success"), // check that "success" is no longer on the page
  ))
  assert.Equal("success", text) // confirm we extracted the word "success" from the page
}
```

The corresponding `root.vugu` file is this:

```HTML
<div id="testdiv">
    <div id="t1">This is a test.</div>
    <button id="run1" @click="c.OnClickRun(event, 2)" :data-whatever="c.Something">run1</button>
    <div id="success" vg-if="c.Success">success</div>
</div>
```

The pattern of:

* Connect to the headless browser in the `chromedp` container
* Tell the browser to navigate to the URL of the `nginx` container
* Inspect and interact with the DOM to carry out the test case
* Confirm the test results

is the same for each test case in `vugu`. Only the last two points differ based on the test itself.

Testing other `vugu` applications should be able to follow a similar pattern.

While this process is not as fast as testing with `go test` it is fast, with tests typically taking between 0.5 and 1.5 seconds, depending on the test and the test conditions.
