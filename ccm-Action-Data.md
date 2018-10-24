> Last updated October 24, 2018 by [akless](https://github.com/akless) - content is up-to-date for *ccm* v18.0.6

# Description

Via _ccm_ Action Data, function calls can be specified in JSON and can therefore also be stored in databases.

_ccm_ Action Data consists of an array that contains the function name as the first element as a string and in the other elements the parameters passed to the function.

To perform the specified function call, the _ccm_ Action Data simply has to be passed to the help function `ccm.helper.action(action,context)`.

# Syntax

`[ function_name, param1, param2, ... ]`

# Example

```js
[ "alert", "Hello, World!" ]
```