### 9/16/2019
### Reading materials:
* [node module wrapper](https://nodejs.org/docs/latest/api/modules.html#modules_the_module_wrapper)
* [a gentle intro to tdd in js](https://jrsinclair.com/articles/2016/gentle-introduction-to-javascript-tdd-intro/)
* [getting started with nodeJS on travisCI](https://docs.travis-ci.com/user/languages/javascript-with-nodejs)
***
### Node Module Wrappers
Before a module's code is executed, Node.js will wrap it with a function wrapper:

`(function(exports, require, module, __filename, __dirname) {
// Module code actually lives in here
})`

#### **exports**
* A reference to the module.exports that is shorter to type
#### **require**
* id `<string>` module name or path
* Returns: `<any>` exported module content
#### **module**
* A reference to the current module
* module.exports is used for defining what a module exports and makes available through require()
#### **__filename**
* The file name of the current module. This is the current module file's absolute path with symlinks resolved.
#### **__dirname**
* The directory name of the current module. This is the same as the `path.dirname()` of the `__filename`.
#### What does this accomplish?
1. It keeps top-level variables (defined with var, const or let) scoped to the module rather than the global object.
2. It helps to provide some global-looking variables that are actually specific to the module.

