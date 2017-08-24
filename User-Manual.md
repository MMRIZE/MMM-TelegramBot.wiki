## Commands list
Try `/commands` in your TelegramBot. Supported commands are dependent on which module you've installed.

## I think it might be better to add command `/XXX` for module `XXXX`...
Okay, maybe I can add those commands with ease. But I think this module as some kind of `interface` between user and `module`. Therefore the best is that the module supports Telegram commands by itself. It is not difficult, really. So, you'd better ask the module developer to support this feature.

By example; I COULD add `/screen on` and `/screen off` in TelegramBot. But I didn't. Because there are so many modules which turn the screen on and off, So I think those commands SHOULD belong to those modules. 

If you get a rejection from module developer, I'll consider implementing that command in TelegramBot.

## Why my TelegramBot doesn't react to my command?
First, your `Mirror` should be running on.

Second, Your `Mirror` should have no error or exception on running currently.

Third, Some commands might not react. Ask the command provider.

Last, If your TelegramBot was out of works(when your mirror was powered off, or your mirror was halted by error...), the old commands are not executed. Because it could make unintended execution. So TelegramBot will ignore old commands.