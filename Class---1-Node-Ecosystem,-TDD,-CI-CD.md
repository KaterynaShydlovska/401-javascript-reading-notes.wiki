## Why would you want to run JavaScript code outside of a browser?

The reason to run JS code outside of a browser is create and work with CLI.That is how most developers interact with npm.

Running JavaScript without/outside a browser means you are using node.js technology to execute your JavaScript code. This type of usage of javascript typically refers to backend programming where your javascript code will interact with your database and can be used to create RESTful APIs.

resours : https://www.quora.com/


## What is the difference between a module and a package?

A package is a file or directory that is described by a package.json file. A package must contain a package.json file in order to be published to the npm registry. For more information on creating a package.json
A module is any file or directory in the node_modules directory that can be loaded by the Node.js require() function.

__Since modules are not required to have a package.json file, not all modules are packages. Only modules that have a package.json file are also packages__

## What does the node package manager do?

* Adapt packages of code for your apps, or incorporate packages as they are.
* Download standalone tools you can use right away.
* Run packages without downloading using npx.
* Share code with any npm user, anywhere.
* Restrict code to specific developers.
* Create Orgs (organizations) to coordinate package maintenance, coding, and developers.
* Form virtual teams by using Orgs.
* Manage multiple versions of code and code dependencies.
* Update applications easily when underlying code is updated.
* Discover multiple ways to solve the same puzzle.
* Find other developers who are working on similar problems and projects.

resourse : https://docs.npmjs.com/about-npm/index.html

npm is included as a recommended feature in Node.js installer. npm consists of a command line client that interacts with a remote registry. It allows users to consume and distribute JavaScript modules that are available on the registry. Packages on the registry are in CommonJS format and include a metadata file in JSON format. Over 477,000 packages are available on the main npm registry.The registry has no vetting process for submission, which means that packages found there can be low quality, insecure, or malicious.Instead, npm relies on user reports to take down packages if they violate policies by being low quality, insecure or malicious. npm exposes statistics including number of downloads and number of depending packages to assist developers in judging the quality of packages.

In npm version 6, the audit feature was introduced to help developers identify and fix vulnerability and security issues in installed packages. The source of security issues were taken from reports found on the Node Security Platform (NSP), and has been integrated with npm since npm's acquisition of NSP.

resours : Wikipedia

## Provide code snippets showing 3 different ways to export a function from a node module

**module.exports = functionName;**

**module.exports = {};**

**module.exports.functionName = functionName;**


_ecosystem_ - The JavaScript ecosystem is a collection of software packages, libraries, and other resources that facilitate development as they integrate with each other.

_Node.js_ - is an open-source, cross-platform, JavaScript runtime environment that executes JavaScript code outside a web browser.

_V8 Engine_ - is an open-source JavaScript engine developed by The Chromium Project for Google Chrome and Chromium web browsers. The project’s creator is Lars Bak. The first version of the V8 engine was released at the same time as the first version of Chrome

_module_ - A module is any file or directory in the node_modules directory that can be loaded by the Node.js require() function.


_package_ - A package is a file or directory that is described by a package.json file. A package must contain a package.json file in order to be published to the npm registry. For more information on creating a package.json

_node package manager (npm)_ -  is two things: first and foremost, it is an online repository for the publishing of open-source Node. js projects; second, it is a command-line utility for interacting with said repository that aids in package installation, version management, and dependency management

_server_ - it is a system that accepts and responds to requests made over a network (receives requests for web file and sends that to the client)

_environment_ - Environment variables are a fundamental part of developing with Node.js, allowing your app to behave differently based on the environment you want them to run in. Wherever your app needs configuration, you use environment variables.

_interpreter_ -This is what reads and understands the code you write. With Node.js, you can use the command prompt on your computer as a JavaScript interpreter

_compiler_ - A program that translates code in one language to another language. It can translate high level languages to low level languages

