For setting up your working environment the following tools, libs and frameworks are required:
* Node.js v0.10.x
* Npm (which comes bundled with Node) v2.1.0+
* Git
* Yeoman
* Angular generator
* Git-up

## Install node
If you need to upgrade or install Node, the easiest way is to use an installer for your platform. Download the appropriate installer for your current operative system from [NodeJS website](https://nodejs.org).

If using linux run:
<pre>
sudo apt-get install nodejs
sudo apt-get install npm
</pre>

## Install/update npm
<pre>
npm install --global npm@latest
</pre>

## Install git
<pre>
$ apt-get install git
</pre>

## Install the Yeoman toolset
<pre>
npm install --global yo bower grunt-cli
</pre>
## Install an AngularJS generator
Install generator-angular using this command:
<pre>
npm install --global generator-angular
</pre>
## Install Git up
https://github.com/aanand/git-up

You need to install ruby and ruby gems 
<pre>
sudo apt-get install ruby
sudo apt-get install ruby-dev
sudo apt-get install rubygems-integration
sudo gem install git-up 
</pre>

## Create a project folder
Create a myApp folder for all your codelab work:
mkdir myApp && cd myApp 

## Git clone repository
<pre>
git clone 
</pre>

## Install dependencies
<pre>
npm install
bower install
</pre>

## Start the server
Run a Grunt task to create a local, Node-based http server on localhost:9000 (or 127.0.0.1:9000 for some configurations) by typing:
<pre>
grunt serve
</pre>
## Stop the server
If you ever need to stop the server, use the Ctrl+C keyboard command to quit your current CLI process.

## Run unit tests
Let’s go back to the command line and kill our Grunt server using Ctrl+C. There is already a Grunt task scaffolded out in our Gruntfile.js for running tests. It can be run as follows:
<pre>
grunt test
</pre>
