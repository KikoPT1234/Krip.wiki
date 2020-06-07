To register an event, you can use the `onEvent` function. It takes in 2 arguments: the event name and a function that will run when the event is triggered.

The function will be passed an `event` object as argument. This object contains a `cancel` method if it's cancellable, as well as any other objects that may be needed.

Example:

```js
onEvent("PlayerJoinEvent", event => {
    // PlayerJoinEvent is not cancellable
    broadcast("Welcome, " + event.player.name + "!")
})
```

```js
onEvent("PlayerChatEvent", event => {
    // PlayerChatEvent is cancellable
    event.cancel()
    event.player.send(format("&cYou're not allowed to chat!"))
})
```

<p align="center"><a href="./Functions">&lt;- Previous</a> | <a href="./Registering-Commands">Next -></a></p>