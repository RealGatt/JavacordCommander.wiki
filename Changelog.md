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
