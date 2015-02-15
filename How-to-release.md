### Testing

 * ✓ Unittests
 * ✓ Benchmarks
 * ✓ General stuff:
   * ✓ new installation
   * ✓ update of previous version (check database!)
   * ✓ register / login / logout
   * ✓ configuration
   * ✓ export/import of json-backup
 * ✓ Plugins:
   * ✓ plugin configuration
   * ✓ install new plugin
   * ✓ check all without data
   * ✓ check all with data
 * ✓ Forms:
   * ✓ add/edit/delete shoes
   * ✓ add/edit/delete body values
 * ✓ Activities:
   * ✓ create via form (try wrong values)
   * ✓ create via upload (tcx, gpx, hrm+gpx, ...)
   * ✓ -> multieditor

### Create zip-file

 * Has `RUNALYZE_VERSION` the correct number?
 * Are `readme.me` and `/inc/tpl/tpl.help.html` adapted?
 * Is the update-file prepared?
 * Checkout repository
   * delete `/tests/`
   * delete `/dev/`
   * delete `.editorconfig`, `.gitignore`, `.travis.yml`
   * build language files (`php ./build/build.php translations`)
   * Attention: look for `.htaccess`
   * Attention: delete `.DS_Store`-files if present
   * create zip

(All this should go into a bash script ...)