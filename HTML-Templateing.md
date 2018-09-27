There are several possibilities to implement a html-template for a ccm-component.

## Variant 1 - JSON definition included in config-file
A common way to implement html-templates in ccm is to include JSON-formatted tag-definitions in a config-file.

>ccm.component.js
```javascript
var component = {

    name: 'blank',

    ccm: 'https://ccmjs.github.io/ccm/ccm.js',

    config: {
      html1: {
        "tag": "div",
        "class": "card",
        "inner": [
          {
            "tag": "img",
            "class": "card-img-top",
            "src": "%img_src%",
            "alt": "%img_alt%"
          },
          {
            "tag": "div",
            "class": "card-body",
            "inner": [
              {
                "tag": "h5",
                "class": "card-title",
                "inner": "%title%"
              },
              {
                "tag": "p",
                "class": "card-text",
                "inner": "%text%"
              }
            ]
          }
        ]
      }
    },

    Instance: function () {

      this.start = callback => {

        this.element.innerHTML = 'Hello, World!';

        this.element.appendChild( document.createElement( 'hr' ) );

        const html1 = this.ccm.helper.html( this.html1, {
          img_src: 'https://ccmjs.github.io/ccm/unit_tests/dummy/image.png',
          img_alt: 'my value for alt attribute',
          title: 'my card title',
          text: 'text of my card'
        } );
        this.element.appendChild( html1 );

        callback && callback();
      };

    }
  };
```
## Variant 2 - outsorce template-file
To make a config-file more readable or to make the templating more interchangeable, the definition can be outsourced in a separate js-file.

>ccm.component.js
```javascript
  var component = {

    name: 'blank',

    ccm: 'https://ccmjs.github.io/ccm/ccm.js',

    config: {
      html2: [ 'ccm.load', 'tpl.card.js' ]
    },

    Instance: function () {

      this.start = callback => {

        const html2 = this.ccm.helper.html( this.html2, {
          img_src: 'https://ccmjs.github.io/ccm/unit_tests/dummy/image.png',
          img_alt: 'my value for alt attribute',
          title: 'my card title',
          text: 'text of my card'
        } );
        this.element.appendChild( html2 );

        callback && callback();
      };

    }

  };
```

>tpl.card.js
```javascript
ccm.files[ 'tpl.card.js' ] = {
  "tag": "div",
  "class": "card",
  "inner": [
    {
      "tag": "img",
      "class": "card-img-top",
      "src": "%img_src%",
      "alt": "%img_alt%"
    },
    {
      "tag": "div",
      "class": "card-body",
      "inner": [
        {
          "tag": "h5",
          "class": "card-title",
          "inner": "%title%"
        },
        {
          "tag": "p",
          "class": "card-text",
          "inner": "%text%"
        }
      ]
    }
  ]
};
```

## Variant 3 - html-files
Last but not least there is a way to import html-files in ccm. This variant is a good solution for beginners who already know html.

>ccm.component.js
```javascript
```

>tpl.card.html
```html
<div class="card">
  <img class="card-img-top" src="{{img_src}}" alt="{{img_alt}}">
  <div class="card-body">
    <h5 class="card-title">{{title}}</h5>
    <p class="card-text">{{text}}</p>
  </div>
</div>
```