# Client-side Component Model (_ccmjs_)

## Grundprinzip

Mit dem JavaScript-Befehl `ccm.start(component, config, element)` kann eine Komponente (`component`) mit einer konkreten Konfiguration (`config`) in einen Webseitenbereich (`element`) eingebettet werden. Die von der Komponente realisierte App wird dann mit dieser Konfiguration im Webseitenbereich angezeigt.

## Beispiel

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

# Client-side Component Model (_ccmjs_)

## Basic Principle

With the JavaScript command `ccm.start(component, config, element)`, a component (`component`) with a specific configuration (`config`) can be embedded in a web page area (`element`). The app realized by the component is then displayed with this configuration in the website area.

## Example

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
