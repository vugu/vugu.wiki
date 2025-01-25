*Note: This document should be considered a draft.*

*Note: We need to document the `tinygo` version as well - to show where the steps differ*

*Note: Can a user who is using Windows please check this to ensure the instructions are correct of Windows.*

*Updated 16/01/2025. **Reason for update:** Any references to the use of `go generate` have been removed. The `vugu` build process stopped using this with commit #[f26ed45](https://github.com/vugu/vugu/commit/f26ed45403e9f9180b81b62c098efcdbcdbff1b0). The issue is a "chicken and egg" problem described on [Reddit](https://www.reddit.com/r/golang/comments/ubwugh/mod_tidy_and_generate_chicken_egg_problem/?rdt=44696). The update also removes the use of a `<script type="application/x-go">` in the `root.vugu` file. The `root.vugu` is now split into the a `root.vugu` and `root.go` file pair as we now recommend. The example also adds a `Post2020()` function to the `Root` which is called from the `root.vugu` file. This provides an example of a simple function call.*

# Building with Go and Deploying with `nginx`

`vugu` applications are just `Go` programs, so they can be built with the standard `go` commands. It is not necessary to use the `vugu` specific `vgrun` command to build the application.

`vugu` applications are also just Web Assembly (`wasm`) programs so they can be served with any web server. It is not necessary to use the development web server described in the [Getting Started](https://www.vugu.org/doc/start) document to serve your `vugu` application, or the follow the [Building and Distribution](https://www.vugu.org/doc/build-and-dist) advice. Both of these approaches can dynamically rebuild the `wasm` file, but this requires a full Go toolchain to be available. This may not be desirable, especially in production environments, when only the final Web Assembly and static assets are to be served.

Here we show you how to build a simple `vugu` application without any additional tooling and then how to serve the resulting application using the standard `nginx` [docker container](https://hub.docker.com/_/nginx).

## Prerequisites

We are going to assume that you have:

* Go installed. At least version v1.22.0 is required as `vugu` depends on the `for` loops changes introduced with Go v1.22.0
* A working version of `vugu` installed. At least at commit [e868298](https://github.com/vugu/vugu/commit/e86829840ead50066cd9560eca3d3a3507f3ede0) as you will need a working `vugugen` command that supports go v1.22.0 or greater. *Note: We'll need to update this to vX.Y.Z*
* Docker installed. At least version 24.0.7.

## Building `vugu` applications with `go`

We are going to start with an empty directory and build everything up from there so that you can see the complete process.

First make the directory called `vugu_plain_go` and change directory into it.

```
mkdir vugu_plain_go
cd vugu_plain_go
```

*Note: If you are using Windows the PowerShell equivalent is:*

```
New-Item -Path "c:\" -Name "vugu_plain_go" -ItemType "directory" 
cd vugu_plain_go
```

### Create the Go module

Next we need to create the Go module for the application.

```
go mod init github.com/vugu-examples/vugu_plain_go
```

You can of course name the module anything you like. If you do you need to remember to be be consistent and replace any reference to `github.com/vugu-examples/vugu_plain_go` with your chosen module name.

Next you'll need to copy a Javascript support file so that you can execute the `wasm` created from using Go.

### Copy the required Go `wasm_exec.js` JavaScript support file

Go needs an Javascript support file in order to execute a `vugu` or any other Web Assembly application. This `Javascript` file defines a number of global Javascript variables which are required to load and execute the `wasm` file that will be generated. The file is called `wasm_exec.js` and we'll reference it from the `index.html` file in the next steps. `wasm_exec.js` is supplied as part of the Go toolchain and will have be installed when you installed Go.

On linux, from within the `vugu_plain_go` directory copy the file like this:

```
cp $(go env GOROOT)/misc/wasm/wasm_exec.js .
```

Windows is a little more complex. If Go was installed in the default location then the following should work using PowerShell, again from within the `vugu_plain_go` directory

``` 
Copy-Item "C:\go\misc\wasm\wasm_exec.js" --Destination "c:\vugu_plain_go"
```

If Go wasn't installed in the default location you need to know what the value of the `GOROOT` environmental variable is. You can find this out by doing

```
go env GOROOT
```

You'll need to replace the `c:\go` part and only that part in the `Copy-Item` command with whatever the `go env GOROOT` command returns.

**It is important that you treat the `wasm_exec.js` file as a static asset file, in the same way as `css` or image files are treated. You also need to make sure that the version you serve matches the version of Go that was used to build the `vugu` application. So you might find it helpful to ensure that the `main_exec.js` file is always copied from the Go SDK location, `$(GOROOT)/misc/wasm/wasm_exec.js`, as part of your deployment process.**

Now we need an basic `index.html` file that can be used to serve our `vugu` application.

### Create a basic `index.html` that can be used to serve the `vugu` application

Now we need an `index.html` file for our web server to serve. This fie serves three purposes:

1. It sets the stylesheets
2. It defines the `vugu` "mount point" `div`, where the application will be inserted into the page.
2. It loads the `wasm` from the web server into the browser where it is executed.

Open an editor and create a file called `index.html` in the `vugu_plain_go` directory with the following contents:

```html
<!doctype html>
<html>
<head>
	<!-- You can change the title of the page to anything you want. -->
	<title>Vugu App</title>
	<meta charset="utf-8"/>
	<!-- Additional style sheets can be added here. The example uses a Bootstrap style sheet. -->
	<link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.4.1/css/bootstrap.min.css">
</head>
	<body>
		<!-- This is CRITICAL. You MUST have a div with an id of "vugu_mount_point" this is where the vugu application will appear on the page -->
		<div id="vugu_mount_point">
			<!-- Add a spinning wheel loading graphic -->
			<img style="position: absolute; top: 50%; left: 50%;" src="https://cdnjs.cloudflare.com/ajax/libs/galleriffic/2.0.1/css/loader.gif">
		</div>

		<script src="https://cdn.jsdelivr.net/npm/text-encoding@0.7.0/lib/encoding.min.js"></script> <!-- MS Edge polyfill -->
		<script src="wasm_exec.js"></script> <!-- load the wasm_exec.js file. This must come before loading the wasm file itself. Now served from the document root. -->
		<script>

			// The following Javascript checks if the browser supports Web Assembly.
			// If it does then it fetches the file /main.wasm and serves it.
			// If the file was fetched ok then we load it into the browser and execute it.
			// If there was an error then we display the error in the vugu_mount_point dev (in red on black text)
			var wasmSupported = (typeof WebAssembly === "object");
			if (wasmSupported) {
				if (!WebAssembly.instantiateStreaming) { // polyfill
					WebAssembly.instantiateStreaming = async (resp, importObject) => {
						const source = await (await resp).arrayBuffer();
						return await WebAssembly.instantiate(source, importObject);
					};
				}
				var mainWasmReq = fetch("/main.wasm").then(function(res) {
					if (res.ok) {
						const go = new Go();
						WebAssembly.instantiateStreaming(res, go.importObject).then((result) => {
							go.run(result.instance);
						});		
					} else {
						res.text().then(function(txt) {
							var el = document.getElementById("vugu_mount_point");
							el.style = 'font-family: monospace; background: black; color: red; padding: 10px';
							el.innerText = txt;
						})
					}
				})
			} else {
				document.getElementById("vugu_mount_point").innerHTML = 'This application requires WebAssembly support.  Please upgrade your browser.';
			}
		</script>
	</body>
</html>
```

It is critical that the `<div id=vugu_mount_point` is set, as this is where vugu will place the running Web Assembly program in the page.

**All of these steps are only required once per project. You don't need to repeat then everytime you change the source code and rebuild the project.**

### The `vugu` application

This application is based on the [`vugu simple`](https://github.com/vugu-examples/simple) example.

Open an editor and create a file called `root.vugu` in the `vugu_plain_go` directory with the following contents:


```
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

And a `root.go` file in the `vugu_plain_go` directory with the following contents:

```
package main

import "time"

type Root struct {
	ShowWasm bool `vugu:"data"`
	ShowGo   bool `vugu:"data"`
	ShowVugu bool `vugu:"data"`
}

// This is hte body of the Post2020 function that is called from the `root.vugu` file
func (c *Root) Post2020() bool {
	return time.Now().Year() >= 2020
}
```

At this point you should have a directory tree in `vugu_plain_go` directory that looks like this:

```
├── go.mod
├── index.html
├── root.vugu
├── root.vugu
├── wasm_exec.js

```

Next we need to build the `vugu` application

### Building the `vugu` application

Building the `vugu` application with the standard Go toolcain takes only three steps.

The first step is to generate the `vugu` glue code. To do this execute:

```
vugugen -s
```

This will create a new `0_components_vgen.go` file and a new `main_wasm.go` file. The "main" is after the package `main` as the code is build as a `main` package by default.

This generated code depends on some third party packages. Before we can build the `vugu` application we need to get these new packages. The simplest way to do this is to use the Go module tooling to fix this for us. All you need to do is to execute:

```
go mod tidy
```

To download any missing dependencies.

We are now, ready to build the `vugu` application. To do this we use the Go toolchain cross compilation abilities, by specifying the value for the `GOOS` and `GOARCH` variables like this:

```
GOOS=js GOARCH=wasm go build -o main.wasm github.com/vugu-examples/vugu_plain_go
```

Here you can see what we specify `js` for JavaScript for the value of `GOOS` and `wasm` for `GOARCH` value which sets the target CPU architecture.

The resulting `wasm` file will be called `main.wasm` Notice that this is the same file name that is being served by the `fetch` Javascript call in the `index.html` file. 

Also we are building the Go package `github.com/vugu-examples/vugu_plain_go` that we defined in the `go.mod` at the beginning and not the `main_wasm.go` file.


If you **change** any `.vugu`, `.go` or `.html` file then you need to rerun the above three commands to rebuild the `vugu` application. The sequence is:

```
vugugen -s
go mod tidy
GOOS=js GOARCH=wasm go build -o main.wasm github.com/vugu-examples/vugu_plain_go
```

The `go mod tidy` isn't necessary if you didn't import any additional Go packages since the last build. If you did and missed it, then the `go build` will fail and ask you to run `go get` to add the missing dependency.

At this point you should have a directory tree that looks like:

```
├── 0_components_vgen.go
├── go.mod
├── go.sum
├── index.html
├── main.wasm
├── main_wasm.go
├── root.go
├── root.vugu
├── wasm_exec.js
```

We are now ready to use `nginx` to serve the `vugu` application

## Serving an `vugu` application using an `nginx` container

In order to demonstrate how to serve a `vugu` application we need a web server. We have picked `nginx` which we are going to run from a Docker container. Any web server will do, so you could use [Apache](https://httpd.apache.org/) if you wanted. The broad principles outlined below are the same for all web servers.

We've chosen to use a `nginx` in a Docker container because it isolates `nginx` and its dependencies from the host machine. It is also more typical of the use in a production setting. This does mean you will need to have a working copy of [Docker](https://docs.docker.com/get-docker/) installed on your machine.

More information about how to use the `nginx` container image can be found on the [nginx blog](https://www.nginx.com/blog/deploying-nginx-nginx-plus-docker/) and on [Dockerhub](https://hub.docker.com/_/nginx)

### Download the `nginx` Docker container image

The fist step is to download the Docker `nginx` image. To do this execute:

```
docker pull image nginx
```

This will download the latest version of the `nginx` container.

### Serving from the `vugu_plain_go` directory

The simplest approach is to serve the files from the `vugu_plain_go` directory. This can be achieving by using the `docker run` command along with a bind mount like this:

```
docker run --name vugu_nginx --mount type=bind,source=.,target=/usr/share/nginx/html,readonly -p 8888:80 -d nginx
```

this mounts the current directory on teh host machine, the `.`, in the `nginx` container as the directory `/usr/share.nginx/html`.

If you now visit `http://localhost:8888` you should see this:

![The vugu app being served from the nginx container](images/building-with-go-and-deploying-with-nginx/simple_app.png)

To stop the `nginx` container you'll need to do:

```
docker stop vugu_nginx
```

To remove the `nginx` you'll need to do:

```
docker rm vugu_nginx
```

You'll need to run both commands before you can execute the `docker run` command again.

This approach has one big advantage. If you change a `.vugu` or `.go` or `html` file and you need tro rebuild the application then a simple `CTRL+F5` keyboard shortcut in the browser will force the browser to refresh. This will serve the newly updated `main.wasm` before loading it into the browser and executing it. You'll then been able to see any changes.

This makes this approach more suitable for local development.

We need to use a `CTRL+F5` and not the simpler `F5` refresh so that we ignore any `wasm` file that the browser has cached locally.

### Serving for production

An alternative approach that may be preferred in production is to build a new container image that contains both the `nginx` web server and the content we want to serve.

To do this we need to create a new container image. Start by opening an editor and create a file called `Dockerfile` in the `vugu_plain_go` directory with the following contents:

```
FROM nginx
COPY index.html /usr/share/nginx/html/
COPY main.wasm /usr/share/nginx/html/
RUN mkdir -p /usr/share/nginx/html/wasm 
COPY wasm/ /usr/share/nginx/html/wasm/
```

We now need to build the new container image. To do this execute this:

```
docker build -t vugu_nginx_with_content .
```

from the `vugu_plain_go` directory. The `.` specifies that the content to be copied (the `main.wasm` the `index.html` and the `wasm` subdirectory) are to be taken from the current directory.

Now if you rerun the container with:

```
docker run --name my_vugu -p 8888:80 vugu_nginx_with_content
```

then visit `http://localhost:8888` again you should see the `vugu` application being served.

To stop the new container the sequence is:

```
docker stop my_vugu
docker rm my_vugu
```

Changes to the `main.wasm` or the `.vugu` or `.go` files won't be picked up via a forced browser refresh this time, because the `nginx` is serving a copy of the files. The files where copied when the container was first created i.e. at the time of the `docker build` command.

However this approach may be preferable in a production environment because the "final" version of the `vugu` application and its supporting assets (other `.html`, `.css` files or images) can be copied into the container. The container is the the artefact that is deployed into the production environment.

## Using the `tinygo` compiler

If you are using the [`tinygo`](https://tinygo.org/) compiler suite to generate your wasm file then "Daniel" on the #vugu Slack channel suggests the following `bash` script
to automate the build and deploy process. *Note:* The script is targeted at Linux. Windows users will need to create a Powershell equivalent.  

```
#!/usr/bin/bash

# note that the wasm_exec.js file used to build this example is the tinygo one,
# it can be copied to the root of the this package by executing:
# cp $(tinygo env TINYGOROOT)/targets/wasm_exec.js wasm_exec.js

echo building with tiny go... 

cp $(tinygo env TINYGOROOT)/targets/wasm_exec.js wasm_exec.js
vugugen -tinygo 
go mod tidy
GOOS=js GOARCH=wasm tinygo build -o main.wasm github.com/vugu-examples/vugu_plain_go
docker stop vugu_nginx; docker rm vugu_nginx
docker run --name vugu_nginx --mount type=bind,source=.,target=/usr/share/nginx/html,readonly -p 8888:80 -d nginx

echo done
```

*Note:* We still regard `tinygo` support as experimental. We are not currently building `vugu` itself with `tinygo`. 
This likely to be reinstated at some point in the future. For `tinygo` to be useful to the majority of users 
[Tinygo Issue #4420](https://github.com/tinygo-org/tinygo/issues/4420) really needs to be fixed. A fix would then allow you to use a standard Go `net/http` packages and they
would behave in the same was as when compiled with a `GOOS=js GOARCH=wasm` target by the standard Go compiler.

## Build tools and automation

This tutorial has tried to be explicit and used only the `go`, and `docker` commands to show how a `vugu` application can be built without any `vugu` specific tooling such as the `vrgun` command. 

However there is no reason why these build commands cannot be added to a `Makefile` or a [`Taskfile`](https://taskfile.dev/) or anything similar.

Similarly, there is no reason why the relevant `docker` commands that are required to build and run the image cannot also be added a deployment script or a `run` and `deploy` steps in `Makefile` or `Taskfile`.

The choice is left up to you as the developer.

## Future steps

Depending on community feedback the `vugu` project may look at supporting some of these steps through new or updated `vugu` tools. But these will reamin optional. You will always be able to build a `vugu` application using just the standard Go tools. 


## Splitting the `root.vugu` file

If you prefer you can split the the `root.vugu` file into two parts. A `root.vugu` file that contains only the HTML parts and a `root.go` file that contains only the Go source code.  Some people, the author included, find this separation of concerns keeps the code cleaner, easier to understand and maintain..

If you choose to do this then the `root.vugu` file will look like this:

```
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

The `root.go` file would then look like this:

```
package main

import "time"

type Root struct {
    ShowWasm bool `vugu:"data"`
    ShowGo bool   `vugu:"data"`
    ShowVugu bool `vugu:"data"`
}

```

The Go build command:

```
GOOS=js GOARCH=wasm go build -o main.wasm github.com/vugu-examples/vugu_plain_go
```

will still work and build all the `.go` files. It does not need to be changed.