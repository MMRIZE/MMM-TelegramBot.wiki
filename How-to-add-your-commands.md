TelegramBot is a bridge interface between user and module. So It is not so useful without supports of other modules.

Adding your command to TelegramBot is very easy.

# 1. Simplest 6 lines solution
Your module might already have some functions to execute.
```javascript
turnOnTV: function() {
  // your code for turning on TV
}
```
In this case, add below function in your module. It's just 6 lines and it would cause no side-effect to your existing codes.
```javascript
getCommands: function(commander) {
  commander.add({
    command: 'tvon',
    callback: 'turnOnTV'
  })
}
```
This makes your command `/tvon` be added in TelegramBot.

When this command `/tvon` is called by a user in Telegram, your callback-function named `turnOnTV` will be executed.
It's really easy, isn't it?

`.getCommands()` function is used for getting available commands of your module. It might be also used for other Commander modules like voice assistants, web admins, sensors, buttons, or any other modules which want to command other modules.

# 2. Use `Notification`
Your module might be commanded by notification already.
```javascript
notificationReceived: function(notification, payload, sender) {
  if (notification == 'turnOffTV') {
    this.turnOffTV()
  }
}
```
In this case, even easier than 1.
```javascript
getCommands: function(commander) {
  commander.add({
    command: 'turnOffTV',
  })
}
```
When `callback` is omitted, TelegramBot send user's command `/turnOffTV` to your `.notificationReceived()` function as 'notification'.

# 3. Reaction
But these two methods are not so good because there is no reaction for the user. We can make your command could response.
```javascript
getCommands: function(commander) {
  commander.add({
    command: 'tvon',
    callback: 'command_turnOnTV'
  })
}

command_turnOnTV: function(command, handler) {
  this.turnOnTV()
  handler.reply("TEXT", "Yes, Sir!")
}

turnOnTV: function() {
  // your code for turning on TV
}
```
When the user tries `/tvon`, `Yes, Sir!` will be responded on Telegram.

# 4. Arguments
Now, we will look the arguments. Each command could get arguments for detailed execution.
```javascript
getCommands: function(commander) {
  commander.add({
    command: 'tv',
    callback: 'command_turnTV'
  })
}

command_turnTV: function(command, handler) {
  console.log(handler.args)
}
```
If a user command `/tv` or `/tv blah blah blah`, Your `handler.args` carries user inputs.
- `/tv` : handler.args = null
- `/tv blah blah blah` : handler.args = 'blah blah blah'
You can parse this input by yourself, Or...
```javascript
getCommands: function(commander) {
  commander.add({
    command: 'tv',
    callback: 'command_turnTV',
    args_pattern : ['on|off']
  })
}
```
You can pre-define pattern of arguements to catch.
- `/tv` : handler.args = null
- `/tv blah blah blah` : handler.args = null
- `/tv on` : handler.args = 'on'
- `/tv please my tv off` : handler.args = 'off'
