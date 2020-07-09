A function is a piece of code designed to perform a certain task. Without functions, code is pretty much useless.

To define a function, we use the *function keyword* or the *arrow syntax*:

```js
// function keyword
function f() {}
// with arguments
function f(a, b) {return a + b}

// anonymous function
const f = function() {}
// with arguments
const f = function(a, b) {return a + b}

// arrow syntax (always anonymous)
const f = () => {}
// with arguments
const f = (a, b) => a + b
// single argument
const f = a => a
```

Inside the function block, you can can put the code to run when the function is called. To call a function, you simply type the function's name followed by an optional list of arguments surrounded by parenthesis:

```js
f(5, 3) // 8
```

There are also some built-in functions, such as `print`, `type`, `format`, `broadcast`, `onEvent` and `registerCommand`.

<p align="center"><a href="./Loops">&lt;- Previous</a> | <a href="./Registering-Events">Next -></a></p>