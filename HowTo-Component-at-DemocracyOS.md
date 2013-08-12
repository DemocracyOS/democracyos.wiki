A component is basically a piece of code that is reusable and / or detachable. Intentionally, all developed components are initially coupled to the main application. Any component that is detachable will, in time, be decoupled from *DemocraciaEnRed* and developed in parallel.

To sum up, a component is anything from class definition to a lib built on top of a bunch of classes, a simple function helper or an asset or even a collection of assets, and more...

There are three types of components at *DemocraciaEnRed*:

* Those intended to work for server only.
* Those intended to work for client only.
* Those intended to work for both server and client.

## Components for server only

Server side components are also called node modules since all backend at *DemocraciaEnRed* is run with [NodeJS](http://nodejs.org).

The minimum structure a module **must** have is:

* A `module-name` folder inside `/lib` directory.
* An `index.js` file within `module-name`.
* A `module.exports` clause inside `index.js` file _exporting_ modules functionality.

Examples are:

* [auth](https://github.com/DemocraciaEnRed/app/tree/development/lib/auth)
* [build](https://github.com/DemocraciaEnRed/app/tree/development/lib/build)
* [db-api](https://github.com/DemocraciaEnRed/app/tree/development/lib/db-api)

## Components for client only

Client side components are developed with [Component](http://github.com/component/component). Their structure is explained in the provided source [wiki](http://github.com/component/component/wiki/Spec).

The minimum structure a component **must** have is:

* A `component-name` folder inside `/lib` directory.
* A `component.json` within `component-name` with keys: `name`, `description`, `dependencies` (if any), `local` dependencies (if any), `scripts`, and `main`.
* An `index.js` file within `component-name` listed in `scripts` and added as `main` too in `component.json`.

The best, simpler and complete way to do the above is installing [Component(1)](http://github.com/component/component#Install) and running

```
$ cd lib
$ component create component-name
$ cd component-name
$ ls
    .gitignore
    History.md
    Makefile
    Readme.md
    component.json
    index.js
```

Which will create also `.gitignore`, `Makefile`, `History.md` and `Makefile` files.

Examples are:

* [proposal-article](https://github.com/democraciaenred/app/tree/development/lib/proposal-article)
* [proposal-options](https://github.com/democraciaenred/app/tree/development/lib/proposal-article)
* [proposal-comments](https://github.com/democraciaenred/app/tree/development/lib/proposal-article)

## Components for both server and client

The use of components for both the client and server the only requirement is to have an `index.js` in combination of a descriptor file `component.json` naming as its main script the same `index.js` used on the server. The key with this type of components is to have common code written once and shared without restrictions.

Examples of this are:

* [regexps](https://github.com/DemocraciaEnRed/app/tree/development/lib/regexps)