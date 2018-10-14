How to load remote content into your web app? How to embed HTML using _ccm_ Components? 

Here are some ways to embed HTML using _ccm_ components:
1. via _ccm_ tags with remote config
1. via _ccm.content.js_ and HTML import
1. using _ccm.start()_
1. via _ccm.content.js_ and remote config 

In detail:

## 1. _ccm_ tags with remote config delivered via the `key`- attribute
```html
<script src="https://ccmjs.github.io/akless-components/menu/versions/ccm.menu-2.4.0.js"></script>
<ccm-menu-2-4-0 key='["ccm.get","https://ccmjs.github.io/akless-components/menu/resources/configs.js","demo"]'></ccm-menu-2-4-0>
```
## 2. via content and HTML import
**Attention**: JSON-Format with Double Quotes required as values of HTML attributes
```html
<script src="https://ccmjs.github.io/akless-components/content/ccm.content.js"></script>
<ccm-content inner='[ "ccm.load", "//kaul.inf.h-brs.de/data/2017/se1/le03.html" ]'></ccm-content>
```
or as nested HTML tag, which is interpreted by _ccm_ as attribute definition:
```html
<script src="https://ccmjs.github.io/akless-components/content/ccm.content.js"></script>
<ccm-content>
  <ccm-load-inner src="https://kaul.inf.h-brs.de/data/2017/se1/le00.html"></ccm-load-inner>
</ccm-content>
```
## 3. Using _ccm.start()_
```html
<body>
<script src="https://ccmjs.github.io/ccm/ccm.js"></script>
<script>
  ccm.start( 'https://ccmjs.github.io/akless-components/content/ccm.content.js', { root: document.body, inner: [ 'ccm.load', 'https://kaul.inf.h-brs.de/data/2017/se1/le00.html' ] } );
</script>
```
## 4. Using _ccm.content.js_ und remote config
```html
<script src="https://ccmjs.github.io/akless-components/content/ccm.content.js"></script>
<ccm-content key='["ccm.get","https://kaul.inf.h-brs.de/data/2017/se1/json/configs.js", "demo"]'></ccm-content>
```