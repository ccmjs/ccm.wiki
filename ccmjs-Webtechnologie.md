> content is up-to-date for *ccmjs* v27.5.0

# Client-side Component Model (_ccmjs_)

## Grundprinzip

Mit dem JavaScript-Befehl `ccm.start(component, config, element)` kann eine Komponente (`component`) mit einer konkreten Konfiguration (`config`) in einen Webseitenbereich (`element`) eingebettet werden. Die von der Komponente realisierte App wird dann mit dieser Konfiguration im Webseitenbereich angezeigt.

Sobald in einer Webseite die `ccm.js` eingebunden ist, steht der `ccm.start`-Befehl zur Verfügung.
Die `latest`-Version findet sich [hier](https://ccmjs.github.io/ccm/ccm.js).
Hier ein Beispiel für die Einbettung einer Quiz-App:

```html
<!DOCTYPE html>
<meta charset="UTF-8">
<body>
<script src="https://ccmjs.github.io/ccm/ccm.js"></script>
<script>
  ccm.start( 'https://ccmjs.github.io/akless-components/quiz/ccm.quiz.js', {
    feedback: true,
    questions: [
      {
        "text": "Funktioniert dieses Beispiel?",
        "input": "radio",
        "answers": [
          { "text": "Ja", "correct": true },
          { "text": "Nein" }
        ]
      }
    ]
  }, document.body );
</script>
```

## Abgrenzung

Bei [W3C-Webkomponenten](https://developer.mozilla.org/en-US/docs/Web/Web_Components) liegt der Fokus auf HTML und der Erweiterung von HTML-Elementen.
Bei der _ccmjs_-Webtechnologie liegt der Fokus auf [JavaScript](https://de.wikipedia.org/wiki/JavaScript) und der Konfigurierbarkeit mittels [JSON](https://de.wikipedia.org/wiki/JavaScript_Object_Notation).
Anders als bei [Angular](https://angular.io/), [React](https://react.dev/) und [Vue.js](https://vuejs.org/) können Komponenten nachträglich zur Laufzeit in Webseiten eingebettet werden.
Die Einbettung funktioniert auch mehrfach in der selben Webseite konfliktfrei in unterschiedlichen Versionen und Konfigurationen.

## Abhängigkeiten

Alle abhängigen Ressourcen wie [HTML](https://de.wikipedia.org/wiki/Hypertext_Markup_Language)-Templates und [CSS](https://de.wikipedia.org/wiki/Cascading_Style_Sheets) sind über die Konfiguration ohne Codeänderung austauschbar.

Hier ein Beispiel für den Austausch des HTML-Templates und des CSS:

```js
ccm.start( 'https://ccmjs.github.io/akless-components/quiz/ccm.quiz.js', {
  css: [ 'ccm.load', 'https://ccmjs.github.io/akless-components/quiz/resources/weblysleek-v2.css' ],
  html: [ 'ccm.load', 'https://ccmjs.github.io/akless-components/quiz/resources/templates-v3.html' ],
  // ...
}, document.body );
```

Abhängige Ressourcen werden mit der Funktion [[ccm.load|Loading-of-Resources]] geladen.
Die Funktion wird hier nicht direkt aufgerufen, sondern erst zur Laufzeit beim Aufruf von `ccm.start`.
[[Abhängigkeiten||Dependencies]] werden deshalb als Array angegeben.



# Client-side Component Model (_ccmjs_)

## Basic Principle

With the JavaScript command `ccm.start(component, config, element)`, a component (`component`) with a specific configuration (`config`) can be embedded in a web page area (`element`). The app realized by the component is then displayed with this configuration in the website area.

As soon as `ccm.js` is integrated into a website, the ccm.start command is available.
The latest version can be found [here](https://ccmjs.github.io/ccm/ccm.js).
Here is an example of embedding a quiz app:

```html
<!DOCTYPE html>
<meta charset="UTF-8">
<body>
<script src="https://ccmjs.github.io/ccm/ccm.js"></script>
<script>
  ccm.start( 'https://ccmjs.github.io/akless-components/quiz/ccm.quiz.js', {
    feedback: true,
    questions: [
      {
        "text": "Does this example work?",
        "input": "radio",
        "answers": [
          { "text": "Yes", "correct": true },
          { "text": "No" }
        ]
      }
    ]
  }, document.body );
</script>
```

## Differentiation

[W3C Web Components](https://developer.mozilla.org/en-US/docs/Web/Web_Components) focuses on HTML and the extension of HTML elements.
The _ccmjs_ web technology focuses on [JavaScript](https://en.wikipedia.org/wiki/JavaScript) and configurability using [JSON](https://en.wikipedia.org/wiki/JavaScript_Object_Notation).
Unlike [Angular](https://angular.io/), [React](https://react.dev/) and [Vue.js](https://vuejs.org/), components can be subsequently embedded in web pages at runtime.
The embedding also works multiple times in the same website without conflict in different versions and configurations.

## Dependencies

All dependent resources like [HTML](https://en.wikipedia.org/wiki/Hypertext_Markup_Language) templates and [CSS](https://en.wikipedia.org/wiki/Cascading_Style_Sheets) are interchangeable via configuration without any code change.

Here is an example of replacing the HTML template and the CSS:

```js
ccm.start( 'https://ccmjs.github.io/akless-components/quiz/ccm.quiz.js', {
  css: [ 'ccm.load', 'https://ccmjs.github.io/akless-components/quiz/resources/weblysleek-v2.css' ],
  html: [ 'ccm.load', 'https://ccmjs.github.io/akless-components/quiz/resources/templates-v3.html' ],
  // ...
}, document.body );
```

Dependent resources are loaded using the function [[ccm.load|Loading-of-Resources]].
The function is not called directly here, but at runtime when `ccm.start` is called.
[[Dependencies||Dependencies]] are therefore specified as an array.