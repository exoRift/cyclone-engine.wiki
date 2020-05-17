# Functions that occur after events
If you'd like to have a function run after an event happens (message, reaction) whether or not a command was executed or not, you can!

Just simply define the functions in your agent constructor.

```js
function PMFunc (msg, results) {
  if (results) { // If a command was executed
    console.log(`${msg.timestamp} - **${msg.author.username}** > *${results.command.name}*`)

    if (msg.channel.id === '1233673') msg.channel.createMessage('You shouldn't be using commands in this channel...')
  }
}

const agent = new Agent({
  Eris,
  token: TOKEN,
  options: {
    postMessageFunction: PMFunc
  }
})
```
### You can also have a function that loops with an interval
```js
const agent = new Agent({
  Eris,
  token: TOKEN,
  options: {
    loopFunction: {
      func: (agent) => console.log('Guilds: ' + agent.client.guilds.size()),
      interval: 1800000 /* 30 minutes */
    }
  }
})
```