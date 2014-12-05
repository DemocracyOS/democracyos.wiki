# View

The `View` base class is located under the `lib/view` directory.

This class is passed a `template` and the `locals` for that template.

```javascript
/**
 * Constructor
 */

function View(template, locals) {
  if (!(this instanceof View))
    return inherit(template, View);

  this.template = template;
  this.locals = locals || {};
  this.build();
}
```
It uses [component/dom](https://github.com/component/dom) to create the view's el along with the `lib/render` component to domify the passed template.

It uses [component/inserted](https://github.com/component/inserted) and [component/removed](https://github.com/component/removed) to know when the template is either inserted or removed from the DOM and call `oninsert` and `onremove` respectively, they then call `switchOn` and `switchOff` if defined on the child view.

#### .bound(method)

It returns the method already bound to the view or it binds it to the view and then returns it.
```javascript
View.prototype.bound = function(method) {
  if (!this._bound[method]) {
    this._bound[method] = this[method].bind(this);
  }

  return this._bound[method];
}
```

#### .bind(event, selector, fn, [capture])

First it binds the `fn` function to the view (if it's passed as a string) and then binds the DOM event on the `selector` to it.

```javascript
View.prototype.bind = function (event, selector, fn, capture) {
  if ('string' === typeof(fn)) {
    fn = this.bound(fn);
  }
  return this.el.on(event, selector, fn, capture);
};
```

#### .unbind(event, selector, fn, capture)

It gets the bound function to the view (if passed as a string) and then unbinds it from the view.

```javascript
View.prototype.unbind = function (event, selector, fn, capture) {
  if ('string' === typeof(fn)) {
    fn = this.bound(fn);
  }
  return this.el.off(event, selector, fn, capture);
};
```

#### .appendTo(el)

Appends `this.el` to `el`. Wrapper for `dom#appendTo`

```javascript
View.prototype.appendTo = function(el) {
  return this.el.appendTo(el);
};
```

#### .refresh()

Empties `this.el` parentNode and renders `this.el` again inside it

```javascript
View.prototype.refresh = function() {
  this.wrapper = this.wrapper || this.el[0].parentNode;
  if (!this.wrapper) return;
  o(this.wrapper).empty().append(this.render());
  return this;
};
```

#### .replace(el)

Empties `el` and appends `this.el` to it


```javascript
View.prototype.replace = function(el) {
  this.wrapper = el;
  this.emit('replace', o(this.wrapper));
  return this.refresh();
};
```

#### .find(selector, context)

Wrapper for `dom#find(selector, context)`


```javascript
View.prototype.find = function(selector, context) {
  return this.el.find(selector, context);
};
```