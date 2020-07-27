# Manage server role access to commands with an ALO permissions system
*ALO - Authority Level Oriented*

### Permission management for commands is an essential part of Discord bots. Especially moderation bots. The Cyclone permissions system allows you to assign authority level numbers to roles of a server and set a minimum authority level required to run a command.

*This grants extreme dynamic potential to bot creators by allowing levels of authority for running commands.*

#### Permissions are generally stored in a database and therefore can be supplied to the Agent constructor initially on bot startup after being loaded from a database.
```js
const agent = new Agent({
  Eris,
  token: TOKEN,
  options: {
    guildOptions: {
      [GUILD_ID]: {
        permissions: {
          ROLE_ID: LEVEL
        }
      }
    }
})
```
- *If due to your code flow, the promise from the database is not resolved, it can be supplied anyway and the agent will await it.*

The agent also comes with a method to ORM the usual database result format into something for the agent to use
```js
const data = knex('guilds').select()
// [{
//   id: '123',
//   permissions: {
//     '123': 5
//   },
//   prefix: '>'
// }]

const agent = new Agent({
  Eris,
  token: TOKEN,
  options: {
    guildOptions: data.then((res) => agent.compileGuildSQL(res))
  }
})
```

However, if a prefix needs to be set/altered while the bot is online, you can use the agent method `Agent.updatePermission(GUILD_ID, ROLE_ID, LEVEL)`

To make sure these changes are pushed to the database, you can assign a "listener" for when a role permission is altered with the `postEventFunctions` system.
```js
const agent = new Agent({
  Eris,
  token: TOKEN,
  options: {
    postEventFunctions: {
      permission: postPermission
    }
  }
})

function postPermission (guildID, roleID, level, oldLevel) {
  const guild = agent.client.guilds.get(guildID)
  const role = guild.roles.get(roleID)

  console.log(`Guild ${guild.name} has changed ${role.name}'s authority level from ${oldLevel} to ${level}`)

  return agent.attachments('guilds')
    .update({
      roles: knex.raw(`jsonb_set(test::jsonb, '{${roleID}}', ?)`, [level]) // Set the property [roleID] of a JSON/JSONB column to level
    })
    .where('id', guildID)
}
```