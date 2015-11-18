Runalyze is developed by runners for runners. Any kind of help is highly appreciated.

### Documentation
Administration/installation documentation on [http://docs.runalyze.com](http://docs.runalyze.com)
User documentation on [http://help.runalyze.com](http://help.runalyze.com)



### Current News

* We have a build script `/build/build.php` to build ...
 * translations (supported languages are defined in `/config_lang.php`)
 * minified js (requires `java / YUI compressor`)
 * minified css (requires `lessc`)
 * our classmap (deprecated, only for non-namespace classes)
 * our pluginmap
* Elevation correction can be done via local GeoTIFF-files
 * download files via http://dwtkns.com/srtm/
 * save them as `/inc/data/gps/srtm/srtm_XX_XX.tif`
* After changing database structure, please ...
 * adapt `/inc/install/structure.sql`
 * adapt `/inc/system/schemes/set.emptyValues.php`