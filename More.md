### Translate a text
If you want to translate a direct text you can use this:
```java
String text = langSelector.processKey("Lang[anotherkey]");
```
### Open selection page
Inside the LanguageSelector is a simple language selection frame that you can use:
```java
LanguageSelectFrame frame = langSelector.openSelectorFrame();
```