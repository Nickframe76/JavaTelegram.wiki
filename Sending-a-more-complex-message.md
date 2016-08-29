JavaTelegram does support both Markup and Html for sending messages. You can use the TextComponent class.
```java
        bot.sendMessage(new TextComponent(ParsingMode.HTML, new TextArea("text", TextType.BOLD),
                new TextArea("text", TextType.ITALIC), new TextArea("text", TextType.CODE),
                new TextArea("text", TextType.PRE_FORMATTED_CODE), new TextArea("text", TextType.BOLD),
                new TextArea("text", TextType.PLAIN), new TextHyperlink("text", "google.com")), "chat_id");
```

TextArea is the area in wich the Text is printend with that particular Markup.
TextHyperlink is a special TextArea that represents a link and does not support any TextType.
The text of this messagge will be printed like this:
_'texttexttext...'_ just with the markup on.

This will print out text in every single way it can be parsed. If you want end the current line and go to a new one just use 
'\n'.

You might have seen that the method uses the 'BaseText' interface.

There are two objects only that implement that interface. RawText and TextComponent.
I've already shown you how to use TextComponent, now let's talk about RawText:

>_TextComponent_ is more like an easy to use text builder and it builds the string for you, adding \<b> or * for you.
>
>_RawText_ is a more direct approach. You write the string and the bot will send the string you wrote as it is. You just >specify the ParsingMode.
>```java
> bot.sendMessage( new RawText("<b>text</b>", ParsingMode.HTML), "chat_id");
>```