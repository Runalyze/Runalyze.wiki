Welcome to the Runalyze wiki!

We're currently migrating from [SourceForge](http://sourceforge.net/p/runalyze/) and [Trac](http://trac.runalyze.de/cgi-bin/trac.fcgi/wiki/WikiStart) to GitHub. Stay tuned.

## Developer Notes

We're currently working on our new major release, Runalyze v2.0. Any kind of request and help is highly appreciated.

### Current News

* we now have a `readme.md`, all external libraries we use have to be referenced there
* elevation correction can now be done via local GeoTIFF-files
 * download files via http://dwtkns.com/srtm/
 * save them as `/inc/data/gps/srtm/srtm_XX_XX.tif`
* after creating some new classes, please call `/inc/system/cli.classmap.php`
* we don't use Minify anymore, instead we build the js-files by our own
 * make sure that you have a current version of YUI compressor in `/build`
 * after changing some javascript files, please call `/build/build-js.php`
 * the file name of the compressor has to be in the build-file
* after changing the database structure, please ...
 * adapt `/inc/install/structure.sql`
 * adapt `/inc/install/runalyze_empty.sql`
 * adapt `/inc/system/schemes/set.emptyValues.php`

### Current TODOs

* full translation
 * missing: language settings for users
* refactor database structure for trainings
* refactor configuration
* user defined zones
* importer: a good way to recognize auto pause