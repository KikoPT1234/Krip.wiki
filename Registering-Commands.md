To register a command, you can use the `registerCommand` function. It takes in 3 arguments: the command name, an object for additional information and the function to run when executed.

Example:
```js
registerCommand("broadcast", {
    // all optional
    permission: "broadcast.kp", // the permission the player must have to execute this command
    permissionMessage: format("&cNo permission"), // the message to send if the player doesn't have permission
    usage: "/broadcast <message>", // the message to send if the command is used incorrectly
    args: ["message"], // the list of arguments
    aliases: ["bc"] // the list of aliases
}, (player, args) => {
    broadcast(string(args[0]))
})
```

<p align="center"><a href="./Registering-Events">&lt;- Previous</a></p>