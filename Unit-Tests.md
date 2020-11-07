## Info

**Unit tests** - are type of test for individual units or components of the app.
A unit might be an individual function, method, precodure, module or object.

**Jest** - is a JavaScript Testing Framework with a focus on simplicity.

***

## Unit tests workflow

* Create in the same folder of your component file **component_name.test.ts**
* Import necessary utilities
* Use **it** method that take two arguments
  * string with short explanation of what objective of your test, for example ('component renders with or without a name')
  * callback func (usually arrow func) where in the body you write what you **expected** of your tests

***

## Examples

Simple react component:

![Simple react component](https://i.imgur.com/lH5Rzcz.png)

Necessary imports and using **beforeEach** and **afterEach** blocks for isolate the effects of a test to itself

![Preparation part](https://i.imgur.com/A6lWri1.png)

**IT** method:

![test itself](https://i.imgur.com/Nor9qDy.png)

## Useful links
* [Other test examples](https://reactjs.org/docs/testing-recipes.html)
* [Jest docs](https://jestjs.io/docs/en/getting-started)