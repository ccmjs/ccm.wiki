# Reserved Keywords

## Instance Configuration

These reserved keywords should not be used as property name in the configuration for a *ccm*-based component instance:

* `component`
* `element`
* `id`
* `index`
* `init`
* `ready`
* `start`
* `update`

...

* `ccm`
* `element`
* `onfinish`
* `parent`
* `root`
* `user`
* `lang`

...

Bei `dataset`-Properties ist nur `key` ein reserviertes Schlüsselwort mit besonderer Semantik. Solange der `dataset` also nicht als `config`  genutzt wird, sind die andern oben genannten Schlüsselwörter unbedenklich.