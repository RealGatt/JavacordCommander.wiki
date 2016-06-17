
# Registering commands

```java
DiscordAPI api = Javacord.getApi(...);
JavacordCommander jcc = new JavacordCommander(api);
jcc.enableSnooper("your.package.here");
```
or
```java
DiscordAPI api = Javacord.getApi(...);
JavacordCommander jcc = new JavacordCommander(api, "your.package.here");
```
By using the second method, the ```enableSnooper()``` method is automatically called.

# Creating Commands

The following is an example command from my own bot [Gasai Bot](https://github.com/RealGatt/GasaiBot)

```java
@Command("botinfo")
@Syntax("botinfo")
@Usage("botinfo")
@Permissions()
@Description("Returns info about the Bot")
@Group("Admin")
@CommandSettings(deleteInitatingMsg = true, sendResponseViaPM = true)
public class BotInfo {
	@IMethod
	public static String command(DiscordAPI discordAPI, Message message, User user, String[] args) {
		MessageBuilder builder = new MessageBuilder();

		builder.append(Settings.getMsgStarter() + " My current name: `" + discordAPI.getYourself().getName() + "`").appendNewLine();
		builder.append(Settings.getMsgStarter() + " My current game: `" + discordAPI.getGame() + "`").appendNewLine();
		builder.append(Settings.getMsgStarter() + " My current profile picture: `" + discordAPI.getYourself().getAvatarUrl()+"`").appendNewLine();
		builder.append(Settings.getMsgStarter() + " Admin Rank Name: `Bot Commander`").appendNewLine();
		builder.append(Settings.getMsgStarter() + " Servers joined: `" + discordAPI.getServers().size()+"`").appendNewLine();

		builder.append( Settings.getMsgStarter() + " Users in Cache: `" + Main.userCache.keySet().size() + "`").appendNewLine();
		message.getAuthor().sendMessage(builder.build());
		builder = new MessageBuilder();
		builder.append(Settings.getMsgStarter() + "I've PM'd you my information, ").appendUser(message.getAuthor());
		return builder.build();
	}
}
```

Commands have to have it's own class, but there can technically be multiple methods (all though I haven't tested this). The Method can be called anything you want.

The @Command annotation defines the command.
> For example, I'd type `/!botinfo` to run this command.

The Syntax, Usage and Description annotations are (for now) just for the Help Message Builder.

CommandSettings has two options. deleteInitatingMsg and sendResponseViaPM. They're pretty self-explanatory.
> `deleteInitatingMsg` will delete the message that called for the command to be run, once a response is received from the method.
> `sendResponseViaPM` will message the initiating user the response given.

The `@Group` tag defines what set of commands it will be a part of. This is to sort the Commands for the Help Message Builder.
> If set to `hidden` it will not be added to the Help Message builder.

`@Permissions` has two values. `value` is a String array, which defines the possible ranks a user must have to run the command. Currently, they only need to have one of the possible ranks.

There is also a boolean called "adminOnly", which requires that the user is added to the "adminUsers" list within the JavacordCommander class.

Usage:
>`@Permissions(value = {"Bot Commander", "My Amazing Rank"}, adminOnly = false)`
If this is used, the user will require either the 'My Amazing Rank' or 'Bot Commander' rank.
