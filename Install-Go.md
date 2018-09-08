This page describes how to install the Go Language toolchain

[TOC]

# Resources

General Go Documentation: https://golang.org/doc/
Installation Instructions: https://golang.org/doc/install
Current Linux Distribution: go1.10.3.linux-amd64.tar.gz

## Install Go

Extract the tar package into _/usr/local_, creating a Go tree in _/usr/local/go_. For example:

~~~~
$ sudo tar -C /usr/local -xzf go1.10.3.linux-amd64.tar.gz
~~~~

Add _/usr/local/go/bin_ to the PATH environment variable. You can do this by adding this line to your _/etc/profile_ (for a system-wide installation) or _$HOME/.profile_:

~~~~
$ export PATH=$PATH:/usr/local/go/bin
~~~~

## Test Installation

Check that Go is installed correctly by setting up a workspace and building a simple program, as follows.

Create your workspace directory, _$HOME/go_. (If you'd like to use a different directory, you will need to set the **GOPATH** environment variable.)

Next, make the directory _src/hello_ inside your workspace, and in that directory create a file named _hello.go_ that looks like:

`package main`

`import "fmt"`

`func main() { fmt.Printf("hello, world\n") }`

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