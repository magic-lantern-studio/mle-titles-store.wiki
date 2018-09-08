This page describes how to install the Go Language toolchain

[TOC]

# Resources

General Go Documentation: https://golang.org/doc/
Installation Instructions: https://golang.org/doc/install
Current Linux Distribution: go1.10.3.linux-amd64.tar.gz

## Install Go

Extract the tar package into _/usr/local_, creating a Go tree in _/usr/local/go_. For example:

$ sudo tar -C /usr/local -xzf go1.10.3.linux-amd64.tar.gz

Add _/usr/local/go/bin_ to the PATH environment variable. You can do this by adding this line to your _/etc/profile_ (for a system-wide installation) or _$HOME/.profile_:

$ export PATH=$PATH:/usr/local/go/bin