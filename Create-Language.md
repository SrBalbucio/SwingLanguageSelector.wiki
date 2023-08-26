To support a language, you must first create a json using this base:
```json
{
  "lang_id": "PT-BR",
  "lang_name": "Português Brasileiro",
  "lang_title": "Selecione um idioma:",
  "lang_selectbutton": "Selecionar" 
  // add the lang keys here
}

// example:
{
  "lang_id": "PT-BR",
  "lang_name": "Português Brasileiro",
  "lang_title": "Selecione um idioma:",
  "lang_selectbutton": "Selecionar",
  "title": "Titulo",
  "description": "Uma descrição"
}
```
To add the language to the LanguageSelector use this:
```java
LanguageSelector langSelector = new LanguageSelector(String: defaultLanguageID);
langSelector.addLanguage(String: pathJson); 
```
You can add the JSON directly too:
```java
langSelector.addLanguage(org.json.JSONObject: json);
```

### hasLanguage
To check if a language exists use:
```java
boolean b = langSelector.hasLanguage(String: id);
```

### getLanguage
To retrieve a language use:
```java
Language lang = langSelector.getLanguage(String: id);
```

### setLanguage
To set the language you should use this:
```java
langSelector.setLanguage(String: id);
```