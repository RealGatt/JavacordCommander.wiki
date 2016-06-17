# 1.0.17
 > Minor Fixes revolving around the @Permissions annotation. No longer uses `rank = {"rank1", "rank2", etc}`, just `@Permissions({"rank1", "rank2", etc)`

# 1.0.15
 > Seems like I have a habit of skipping versions... Oops. 1.0.15 fixes an issue I randomly found that would cause the bot not to send anymore messages, and require a restart. It was triggered when a user sent a PM to the bot with the command initiator, and the bot would try and get the receiving channel, and couldn't.

# 1.0.13
 > Loads of changes between 1.0.6 and 1.0.13. Here's a quick rundown;

 > The Command Method allows for the following return types; `String`, `String[]`, `List<String>` and `File`.
 > If you return a String[] or a List<String> it will send each value individually.
 > If you return a File, it will *obviously* send the File *wow*.
 
 > Changes to the MessageManager!
 > You can now specify the time between checks in milliseconds. Check [here](http://vps.gatt.space:8080/job/JavacordCommander/javadoc/space/gatt/JavacordCommander/JavacordCommander.html) for methods.

 > While we're on the topic of JavaDocs, [here you go!](http://vps.gatt.space:8080/job/JavacordCommanderDocs/javadoc/overview-summary.html)

# 1.0.6
 > Adds a 2000 character limit bypass to sending messages. Will now split messages every 1980 characters and send them using the MessageManager class to bypass the rate-limits :smile: 

# 1.0.5
 > I honestly forgot what I changed w/ this version. Whoops.

# 1.0.4
 > Breaks up the Help Message into a List<String> of less than 2000 characters per object to allow the bypassing of the 2000 Character Limit. See [here](https://github.com/RealGatt/GasaiBot/blob/master/src/space/gatt/GasaiBot/commands/Admin/Help.java) for an example.

## 1.0.3
 > Added a Admin Permission Bypass
 
 ```java
 JavacordCommander#setAllowAdminBypass(boolean)
 ```
 > This ignores the permission requirement for Admin Users

## 1.0.2
 > Added the Game Setting to the Settings Class, since Gasai Bot needed it and because I was lazy.
 
 > Fixed some backend
 
## 1.0.1
 > Realised that it never actually registered any listeners... Fixed that
 
## 1.0.0
 > Inital Release. Never worked technically.
