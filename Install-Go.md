This page describes how to install the Go Language (Golang) toolchain. Go is used to implement the Wizzer Works Asset Management Server (AMS).

## Table of Contents
* [Resources](#resources)
* [Dependencies](#dependencies)
* [Download Go](#download-go)
* [Install Go](#install-go)
  * [Test Installation](#test-installation)

# Resources

* General Go Documentation: https://golang.org/doc/
* Installation Instructions: https://golang.org/doc/install
* Current Linux Distribution: _go1.11.linux-amd64.tar.gz_

# Dependencies

These instructions have the following package dependencies:

~~~~
$ sudo apt-get install git curl
~~~~

# Download Go

The Go toolchain may be downloaded from https://golang.org/dl/.

# Install Go

Extract the tar package into _/usr/local_, creating a Go tree in _/usr/local/go_. For example:

~~~~
$ sudo tar -C /usr/local -xzf go1.11.linux-amd64.tar.gz
~~~~

Add _/usr/local/go/bin_ to the PATH environment variable. You can do this by adding this line to your _/etc/profile_ (for a system-wide installation) or _$HOME/.profile_:

~~~~
$ export PATH=$PATH:/usr/local/go/bin
~~~~

## Test Installation

Check that Go is installed correctly by setting up a workspace and building a simple program, as follows.

Create your workspace directory, _$HOME/go_. (If you'd like to use a different directory, you will need to set the **GOPATH** environment variable.)

Next, make the directory _src/hello_ inside your workspace, and in that directory create a file named _hello.go_ that looks like:

~~~~
package main

import "fmt"

func main() { fmt.Printf("hello, world\n") }
~~~~

Then build it with the go compiler:

~~~~
$ cd $HOME/go/src/hello
$ go build
~~~~

The command above will build an executable named _hello_ in the directory alongside your source code. Execute it to see the greeting:

~~~~
$ ./hello
hello, world
~~~~

If you see the "_hello, world_" message then your Go installation is working.

You can run "_go install_" to install the binary into your workspace's bin directory or "_go clean -i_" to remove it.

# Download and Install Glide

Glide is a package management system for Go.
* Resources: https://glide.sh/

## Install Glide
To install glide, do the following:

~~~~
$ mkdir mle-titles-store/AMS
$ export GOPATH=`pwd`/mle-titles-store/AMS
$ mkdir mle-titles-store/AMS/bin
$ export GOBIN=`pwd`/mle-titles-store/AMS/bin
$ export PATH=$GOBIN:$PATH
$ cd $GOPATH
$ curl https://glide.sh/get | sh
~~~~

Glide will be installed into **$GOBIN** (i.e. _mle-stitles-store/AMS/bin/glide_)

# Install gin
Gin is a HTTP web framework written in Go.
* Resources: https://github.com/gin-gonic/gin):

Download and install gin by doing:
~~~~
$ go get -u github.com/gin-gonic/gin
~~~~

# Go IDEs
The following IDEs have been investigated for supporting programming in Go.

## Visual Studio Code
* Download: https://code.visualstudio.com/
* Installation Instructions: https://code.visualstudio.com/docs/setup/linux
* Add Go extension: Launch VS Code Quick Open (Ctrl+P), paste the following command, and press enter
~~~~
ext install ms-vscode.Go
~~~~

See attached file, ams-go.sh, for a shell script that can be used to start up Visual Studio Code targeting mle-studio-store AMS Go Workspace.