# _ccm_ Actions
The JSON format does not allow functions. Therefore, we had to look for a workaround, to get functions included into JSON structures. There a two main ways to include functions into JSON data structures:
* use placeholders, e.g. %function_name%
* use _ccm_ actions, e.g. [ "ccm.get", "path" ]
* use name of global function, e.g. [ "function_name", "parameters" ]

In detail:

## 1. use placeholders

## 2. use _ccm_ actions

## 3. use name of global function
```
<script>

  window.fun = ( param ) => { console.log( param ) };

</script>

<script src="https://ccmjs.github.io/akless-components/menu/versions/ccm.menu-2.4.0.js"></script>
<ccm-menu-2-4-0 key='{
    "css": ["ccm.load", "https://ccmjs.github.io/akless-components/menu/resources/tabs.css"],
    "data": {
      "entries": [
        {
          "title": "Menu Item A",
          "content": "Content of menu entry A",
          "actions": [ [ "fun", "A1" ], [ "fun", "A2" ] ]
        },
        {
          "title": "Menu Item B",
          "content": "Content of menu entry B",
          "actions": [["console.log", "Performed action of menu entry B."]]
        },
        {
          "title": "Menu Item C",
          "content": "Content of menu entry C",
          "actions": [["console.log", "Performed action of menu entry C."]]
        }
      ]
    }
  }'></ccm-menu-2-4-0>
``` 
