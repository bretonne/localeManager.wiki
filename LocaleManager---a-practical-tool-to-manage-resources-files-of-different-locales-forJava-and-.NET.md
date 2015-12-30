A problem I have been facing recently during software development with localization support is that the en_US base locale files change from time to time as new strings are added to codes and it is hard to keep the files for other locales in sync. I couldn't find any simple and free tool like this on the web so I decided to develop it by myself.

This app allows a user to select a base locale and any other locale or locales to work on. Then it displays the name and value of resources in a table. Users can keep track of which entries need to be translated or simply work on this table to fill all the blanks. The changes will be saved with UTF8 encoding.

It supports two types for resource files:
.properties files for Java or Flex
.resx files for .Net
The assumptions are that users follow the common practices for locale folders: use a separate folder for each locale. So they normally look like:
locale-
--- en_US - resource files in English
--- de - resource files in German
--- fr - resource files in French

For .Net Developers, you can refer to my article about ResourceBundle to see how it is possible to organize resource files this way for .Net applications including WPF applications.

This executable that includes the translate function can be found at localemanager/downloads.  I didn't open source the part with the Translate API because I didn't spend time to externalize the developer app ID so my app ID is in the code.  It will be troublesome for everybody to request their own Bing Translate developer app ID from Microsoft if they want to use the tool.

It is a C# implementation. The sources for the initial version are also available on Google, but later I started using my own svn and the codes on Google are far from the latest. 
