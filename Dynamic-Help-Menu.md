# Build a help command using the dynamic help menu creator
Every bot needs a help menu. Build a command that generates one from supplied commands in a nice-looking embed.

### The agent includes a command to automate this process and can be done like so:

```js
const {
  embed
} = agent.buildHelp({
  description: 'This is a really cool bot that does stuff',
  supportServerInviteCode: 'DjYykuz', // The code of the invite, don't include the URL
  color: 3277055, // An integer color to set as the sidebar color. A helpful tool: https://shodor.org/stella2java/rgbint.html
  prefixImage: 'https://static.thenounproject.com/png/417823-200.png', // An image that represents your prefix
  version: '1.2.0', // The version of your bot
}, 1 /* The page of your help menu (automatically 1) */)
```
*This builds an embed object that can be sent to Discord.*

Commands, replacers, and react commands are automatically separated into different pages. If a page is too many characters, it's automatically split.

Use an [integer color calculator](https://shodor.org/stella2java/rgbint.html) to get a color value for your sidebar.

### If you don't want to use buildHelp and want to make your own custom help menu, you can
- use the `pages` property returned by `buildHelp`
- use `Command.info` and compile your command info strings into a help menu

*It's generally bad practice to add commands after the agent has been constructed and therefore, the generator does not update with added commands*