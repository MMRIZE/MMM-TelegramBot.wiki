# How to design your command
## You cannot tell first
Because your module doesn't know which chat rooms are on the Telegram. You should acquire `id of chat` first to tell something to the user. You cannot assume chat_id. The chat rooms could be destroyed, newly created, or just `id` could be changed. Don't assume.
But if you want, you can get and store `chat id` from `MessageHandler`. But keep in mind, the `id` might be invalid in future or not.
Therefore, It's not so good practice to tell something to the user without commands. Just react after getting commands from the user.

However, for the admin, you can tell to admin whenever you want. Send notification to `MMM-TelegramBot`, it will be shown in chat room of admin. 
```javascript
this.sendNotification('TELBOT_TELL_ADMIN', "Temperature is too high...")
```

## reply() and say()