## 22.1.0

* Added support for Node.js v22
* Removed Node.js v21
* **Breaking change** moved install-time libraries to a .Net version agnostic folder.  
Will now compile to `node_modules/edge-js/lib/bootstrap/bin/Release/` without the added .NET Framework version identifier
* Major improvements to .NET Core run-time assembly resolver 
* C++ build tools updated to support c++ 20 required for Node.js 22
* Updated C++ reference libraries to support c++ 20
* Merged [#494](https://github.com/tjanczuk/edge/pull/494)
* Removed unnecessary folders from package [#200](https://github.com/agracio/edge-js/issues/200)
* Updated README
* CI and local test improvements and clean-up
* New Nuget release for Scripting Node.Js from CLR
* Updated build tools to support new Node.js versions for Nuget packaging
