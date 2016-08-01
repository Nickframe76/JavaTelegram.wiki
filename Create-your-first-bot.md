Creating a bot is simple!

```java
package me.niccolomattei.samplebot;

import me.niccolomattei.api.telegram.Bot;

public class SampleBot {
    public static final Bot bot = new Bot("your-token");
    public static void main(String[] args) {
        bot.init();
        bot.sendMessage("I'm working!", "chatid");
    }
}
```

This is literally how small a bot can be. I made the bot variable a constant, because your token should not change while operating with the bot.

`````bot.init();````` Initializes the bot. It is not *REALLY* necessary if your purpose is just to send a message. But if you want to be able to receive messages and stuff it is a requirement.

`````bot.sendMessage(text, chat_id)````` Sends a message at the specified chat_id. It should work with channels aswell, but since 'chat_id' is a string, but I've never tried that out!

All the bot.sendXxxx methods follow the telegram api. I've included for each method a base with the required parameters and one with all the parameters.