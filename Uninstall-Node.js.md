This page describes how to uninstall Node.js using NVM.

The content on this page is derived from a [Digital Ocean Tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04) and is not owned or copyrighted by Wizzer Works.

To uninstall a version of Node.js that you have enabled using nvm, first determine whether or not the version you would like to remove is the current active version:

~~~~
$ nvm current
~~~~

If the version you are targeting is not the current active version, you can run:

~~~~
$ nvm uninstall node_version
~~~~

This command will uninstall the selected version of Node.js.

If the version you would like to remove is the current active version, you must first deactive nvm to enable your changes:

~~~~
$ nvm deactivate
~~~~

You can now uninstall the current version using the uninstall command above, which will remove all files associated with the targeted version of Node.js except the cached files that can be used for reinstallment.