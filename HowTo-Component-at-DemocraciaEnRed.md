A component is basically a piece of code that is reusable and / or abstractable. Intentionally, initially developed components are coupled to the application, but always intended to be reused. Any component that is abstractable will, in time, be decoupled from _DemocraciaEnRed_ and developed in parallel.

There are three types of components for _DemocraciaEnRed_:

* Those intended to work for server only.
* Those intended to work for client only.
* Those intended to work for both server and client.

## Components for server only

Server side components are also called node modules since all backend for _DemocraciaEnRed_ is run with [NodeJS](http://nodejs.org). 

## Components for client only

Client side components are developed with [Component](http://github.com/component/component). Their structure is explained in the provided source [wiki](http://github.com/component/component/wiki/Spec).

!!! TODO

The minimum structure a component *must* have is:

* A `component-name` folder inside `/lib` directory.
* A `component.json` within `component-name` with keys: `name`, `description`, `dependencies` (if any), `local` dependencies (if any), `scripts`, and `main`.
* An `index.js` file within `component-name` listed in `scripts` and added as `main` too in `component.json`.

The best, simpler and complete way to do the above is installing [Component(1)](http://github.com/component/component#Install) and running

```sh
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
* [proposal-article](http://github.com/democraciaenred/app/tree/development/lib/proposal-article)
* [proposal-options](http://github.com/democraciaenred/app/tree/development/lib/proposal-article)
* [proposal-comments](http://github.com/democraciaenred/app/tree/development/lib/proposal-article)

## Components for both server and client

!!! TODO