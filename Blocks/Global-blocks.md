A global block is either a header, mobile menu or footer. They're all optional (e.g. you could skip having a mobile menu if your header can convert to one using breakpoints). 

## Creating a new global block

### Files
First, decide on a name, any global blocks should go under `HEAD`, `MOBI` or `FOOT` (i.e. `HEAD/Site`, `MOBI/Site` and `FOOT/Site`). 

Create the "backend" and "frontend" files for the global block, in the same manner as before, e.g.
* "Backend file" `{{child-theme}}/includes/MWB/Block/HEAD/HEADSite.php`
* "Frontend file" `{{child-theme}}/resources/views/block/HEAD/HEADSite.twig`

It'll be easiest to duplicate an existing global block's files for that type, like `HEAD001` for headers, e.g.:
- ["Backend file"](https://gitlab.com/visix/wordpress/themes/mwb-modules-base/-/blob/master/includes/MWB/Block/HEAD/HEAD001.php)
- ["Frontend file"](https://gitlab.com/visix/wordpress/themes/mwb-modules-base/-/blob/master/resources/views/block/HEAD/HEAD001.twig)

### Admin selection
In the WordPress admin under "Appearance" > "Customise", you can choose between different pre-built global blocks. These will be populated automatically from the global block classes included in the child theme. Eg. if you copy mwb-modules-base/includes/MWB/Block/HEAD/HEAD001.php into the child theme in the same location, this will become available in the Headers option.

## ACF fields

Their ACF field groups are displayed under "Appearance", in options pages for "Header", "Mobile Menu" and "Footer".