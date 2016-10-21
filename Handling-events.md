Handling events in the API is very easy!

To handle an event you'll need to create a class that implements the `EventHandler` interface. This interface does not have any methods to implement. It is just a way to indicate that the class you are working with is supposed to have methods that handle events.

The empty body of the class should look like this:
```java
package me.niccolomattei.mattozbot;

import me.niccolomattei.api.telegram.events.EventHandler;

public class Listener implements EventHandler{
    
}
```
To handle an event we need to add a method with the only parameter wich should be a class that extends 'Event'. To be fully registred we will need to add the `@EventMethod` to the method declaration.

So our class should look like this now:
```java
package me.niccolomattei.mattozbot;

import me.niccolomattei.api.telegram.events.EventHandler;
import me.niccolomattei.api.telegram.events.EventMethod;
import me.niccolomattei.api.telegram.events.defaults.ReceiveMessageEvent;

public class Listener implements EventHandler{

    @EventMethod
    public void onMessage(ReceiveMessageEvent event) {
        //do stuff  
    }    
    
}
```

The method name *is not* important, so don't worry about calling your method. 
As you can see I used ReceiveMessageEvent, but that is not the only one available in the API. Five default events are included in the API:
* ReceiveMessageEvent - *triggered when a message is received*
* ModifyMessageEvent - *triggered when a message is edited*
* CallbackQueryReceivedEvent - *triggered when a callback query is received; es: when an inline-button is pressed*
* InlineQueryReceivedEvent - *triggered when an inline query is received*
* ChosenInlineResultReceivedEvent - *triggered when a chosen inline result is received*

All right, now that we know how to make all of this, we just need to register the class that we've just created.
In our main method we're going to put this line:
```java
EventManager.registerEventHandler(new Listener());
```
This **is needed** to make our event work, otherwise it is not going to work!