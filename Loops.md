A loop is a piece of code that should run many times:

```js

for (let i = 0; /* declaration */ i < 10; /* executes while condition is truthy */ i++ /* executes every loop */) {
    print(i)
}
// will print 0, 1, 2, 3, 4, 5, 6, 7, 8 and 9
```

While loops will only stop when the value is no longer truthy:
```js
let i = 10
while (i > 0) {
    i--
}
// will run 10 times
```

<p align="center"><a href="./If-Expressions">&lt;- Previous</a> | <a href="./Functions">Next -></a></p>