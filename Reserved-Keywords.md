# Reserved Keywords

## Dataset

Property names of a *ccm*-based record do not have reserved keywords that can not be used.
However, the property `key` of a dataset has special *ccm*-specific semantics.

Once the data set is used as a configuration for a ccm-based component instance, the reserved keywords described in the next section must be noticed.

## Instance Configuration

These reserved keywords should not be used as property name in a configuration for a *ccm*-based component instance:

* `component`
* `element`
* `id`
* `index`
* `init`
* `ready`
* `start`
* `update`

These reserved keywords can be used but have *ccm*-specific semantics:

* `ccm`
* `element`
* `ignore`
* `lang`
* `onfinish`
* `parent`
* `root`
* `user`
