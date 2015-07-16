# Introduction

Browserify uses CommonJS for its module system, but there are many plugins out there that you may want use that are not CommonJS compatible. Maybe a plugin which depends on jQuery and doesn't export anything, rather it simply attaches itself to $. Perhaps you're electing to not include the entire jQuery library in your bundle and instead requesting it from a CDN. You can use Browserify Shim to inject a jQuery reference into your bundle so that it is accessible in any module with `require('jquery')`. Then your module has an explicit dependency, and Browserify knows that you're referencing something outside of the bundle.

For an in-depth understanding of how to use Browserify Shim [check out the docs](https://github.com/thlorenz/browserify-shim).

# Usage

For info on how to shim things into your project, check out the [Browserify Shim docs](https://github.com/thlorenz/browserify-shim)

By default Eta shims `jQuery` into your project after you run `gulp init`, making the assumption that it is being pulled in externally from a CDN or something.