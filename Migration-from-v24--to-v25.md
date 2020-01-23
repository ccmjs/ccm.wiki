# Changes ccm v25.0.0:
* moved not framework-relevant helper functions to extern ES6 module
* bug fix for checking expired token
* import property for loading a function can be given by URL hash code
* added support of ‘beforeCreation’, ‘afterCreation’ and ‘onReady’ callback in config
* removed loading icon as initial content
* each instance knows his Shadow DOM via property ‘shadow’
* bug fix for throw exception on invalid component filename in ccm.helper.convertComponentURL
* bug fix for ignore of comments in HTML templates
* ccm.helper.html can process SVG tags inside of ccm HTML data

# Migration v24 => v25
* add loading icon as initial content via _beforeCreation_ and _afterCreation_ Callback