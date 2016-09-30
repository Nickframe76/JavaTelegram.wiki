Creating a command is also easy!

To create a command we will need a class that imports the CommandListener interface; CommandListener has only one method, 
```java
void onCommand(String commandname, String[] args, User from, long chat_id, ChatType chatType)
```
so this means that only one command method can be made in one class. Obviously more commands can be made in the same method, and I'm gonna show you how you can make them later, but first let's look at our blank class:
```java
package me.niccolomattei.mattozbot;

import me.niccolomattei.api.telegram.Chat;
import me.niccolomattei.api.telegram.User;
import me.niccolomattei.api.telegram.commands.CommandListener;

public class Command implements CommandListener  {
    
    public void onCommand(String commandname, String[] args, User from, long chat_id, Chat.ChatType chatType) {
        //do stuff
    }
    
}
```
This is pretty standard.
* commandname - *commandname is the name of the command.***Note that the '/' is not included in the name**
* args - *args are the command arguments; each one of them is split by the space char*