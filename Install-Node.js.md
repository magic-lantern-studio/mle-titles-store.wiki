This page describes how to install Node.js using NVM.

The content on this page is derived from a [Digital Ocean Tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04) and is not owned or copyrighted by Wizzer Works.

An alternative to installing Node.js through apt is to use a specially designed tool called nvm, which stands for "Node.js version manager". Rather than working at the operating system level, nvm works at the level of an independent directory within your home directory. This means that you can install multiple, self-contained versions of Node.js without affecting the entire system.

Controlling your environment with nvm allows you to access the newest versions of Node.js and retain and manage previous releases. It is a different utility from apt-get, however, and the versions of Node.js that you manage through it are distinct from the distro-stable version of Node.js available from the Ubuntu repositories.

To start off, we'll need to get the software packages from our Ubuntu repositories that will allow us to build source packages. The nvm script will leverage these tools to build the necessary components:

~~~~
$ sudo apt-get update
$ sudo apt-get install build-essential libssl-dev
~~~~

Once the prerequisite packages are installed, you can pull down the nvm installation script from the project's GitHub page. The version number may be different, but in general, you can download it with curl:

~~~~
$ curl -sL https://raw.githubusercontent.com/creationix/nvm/v0.33.8/install.sh -o install_nvm.sh
~~~~

And inspect the installation script with nano:

~~~~
$ nano install_nvm.sh
~~~~

Run the script with bash:

~~~~
$ bash install_nvm.sh
~~~~

It will install the software into a subdirectory of your home directory at _~/.nvm_. It will also add the necessary lines to your _~/.profile_ file to use the file.

To gain access to the nvm functionality, you'll need to log out and log back in again, or you can source the _~/.profile_ file so that your current session knows about the changes:

~~~~
$ source ~/.profile
~~~~

Now that you have nvm installed, you can install isolated Node.js versions.

To find out the versions of Node.js that are available for installation, you can type:

~~~~
$ nvm ls-remote
~~~~

~~~~
Output
...
         v8.5.0
         v8.6.0
         v8.7.0
         v8.8.0
         v8.8.1
         v8.9.0   
         v8.9.1   
         v8.9.2   
         v8.9.3   
->      v8.9.4   (Latest LTS: Carbon)        
~~~~

As you can see, the newest LTS version at the time of this writing is v8.9.4. You can install that by typing:

~~~~
nvm install 8.9.4
~~~~

Usually, nvm will switch to use the most recently installed version. You can explicitly tell nvm to use the version we just downloaded by typing:

~~~~
nvm use 8.9.4
~~~~

When you install Node.js using nvm, the executable is called node. You can see the version currently being used by the shell by typing:

~~~~
node -v
~~~~

~~~~
Output
v8.9.4
~~~~