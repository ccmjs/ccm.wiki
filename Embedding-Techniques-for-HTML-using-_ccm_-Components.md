# Embedding Techniques for HTML using _ccm_ Components
How to load remote content into your web app? How to embed HMTL using _ccm_ Components. 

There are several ways to embed HMTL using _ccm_ Components:
1. via HTML tags
1. via content und HTML import (attention: JSON-Format with Double Quotes used in HTML attributes)
1. via content und JavaScript loading HTML
1. via content und remote config 

In detail:

## 1. HTML tags
```
<script src="https://ccmjs.github.io/akless-components/menu/versions/ccm.menu-2.4.0.js"></script>
<ccm-menu-2-4-0 key='["ccm.get","https://ccmjs.github.io/akless-components/menu/resources/configs.js","demo"]'></ccm-menu-2-4-0>
```
## via content und HTML import (attention: JSON-Format with Double Quotes used in HTML attributes)
```
<script src="https://ccmjs.github.io/akless-components/content/ccm.content.js"></script>
<ccm-content inner='[ "ccm.load", "//kaul.inf.h-brs.de/data/2017/se1/le03.html" ]'></ccm-content>

// or as nested Attribut:

<ccm-content>
  <ccm-load-inner src="https://kaul.inf.h-brs.de/data/2017/se1/le00.html"></ccm-load-inner>
</ccm-content>

```
## 2. Using _ccm.content.js_ und JavaScript loading HTML
```
<body>
<script src="https://ccmjs.github.io/akless-components/content/ccm.content.js"></script>
<script>
  ccm.start('content',{ root: document.body, inner: [ 'ccm.load', 'https://kaul.inf.h-brs.de/data/2017/se1/le00.html' ] });
</script>

```
## 3. Using _ccm.content.js_ und remote config
```
<script src="https://ccmjs.github.io/akless-components/content/ccm.content.js"></script>
<ccm-content key='["ccm.get","https://kaul.inf.h-brs.de/data/2017/se1/json/configs.js", "le04"]'></ccm-content>
```