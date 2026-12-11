# OpenWOB

[WOB](https://www.rijksoverheid.nl/onderwerpen/wet-openbaarheid-van-bestuur-wob) items are public documents which are provided by the (local)government.

OpenWOB is an interface to the REST API for querying WOB items.

* [Repository](https://bitbucket.org/openwebconcept/plugin-openwob/src)
* [Documentation](https://openwebconcept.bitbucket.io/openwob/index.html)

## Requirements

The following plugins must be installed and active:

* [Meta Box](https://wordpress.org/plugins/meta-box/)
* [Meta Box Group](https://metabox.io/plugins/meta-box-group/), in either the `metabox-group` or the `meta-box-group` plugin directory

Meta Box Group is not in the `Requires Plugins` plugin header, because the header can't accept two directory names for one plugin. The plugin checks for it itself.
