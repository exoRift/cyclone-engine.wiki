# Dynamic agent/handler info
Say you want to access your attachments or commands in your command action. This can be done through the agent class that is passed to command actions.

```js
new Command({
  name: 'command'
  desc: 'The command description',
  action: ({ agent }) => ...
})
```

**List of accessible info through this method**
Info|Path
-|-
Client|`agent.client`
Command Handler|`agent.commandHandler`
Reaction Handler|`agent.reactionHandler`
Attachments|`agent.attachments`
Commands|`agent.commandHandler.getCommand('name')`
Replacers|`agent.commandHandler.getReplacer('name')`
React Commands|`agent.reactionHandler.getReactCommand('emoji')`
Guild Data|`agent.guildData`