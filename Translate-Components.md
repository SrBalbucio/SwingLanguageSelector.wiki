To start translating a component, just add it to the LanguageSelector using this:
```java
LanguageSelector langSelector = new LanguageSelector(String: defaultLanguageID);
langSelector.addComponent(Component: comp);
langSelector.addFrame(JFrame: frame);
```
In a frame it is recommended to use ``addFrame`` using SwingUtilities:
```java
JFrame frame = new JFrame("Frame Teste");
frame.setVisible(true);
SwingUtilities.invokeLater(() -> {
     langSelector.addFrame(frame);
});
```
To create translatable components they should look like this:
```java
// Lang[<key>]
JButton button = new JButton("Lang[button]");
```