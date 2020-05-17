# Dynamic agent/handler info
Say you want to access your attachments, commands, or blacklist in your command action. This can be done through the agent class that is passed to command actions.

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
Attachments|`agent.attachments`
User Blacklist|`agent.userBlacklist`
Commands|`agent.commandHandler.getCommand('name')`
Replacers|`agent.commandHandler.getReplacer('name')`
React Commands|`agent.reactionHandler.getReactCommand('emoji')`