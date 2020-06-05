If expressions are used to check if a value is **truthy** or **falsy**.

But what does 'truthy' and 'falsy' mean?

A value is falsy if it is one of the following:
- `null`
- `false`
- `0`
- `""`

If the value is not in that list, then it is truthy.

If expressions only run a piece of code if the value specified is truthy. Example:

```js
const number = 4
if (number < 5) print("smaller") // will print "smaller" because 4 is less than 5
```

There are also else and else if expressions:

```js
const number = 5
if (number > 5) print("greater")
else if (number == 5) print("equal") // will print "equal" because 5 is equal to 5
else print("less")
```

<p align="center"><a href="./Conditions">&lt;- Previous</a> | <a href="./Loops">Next -></a></p>