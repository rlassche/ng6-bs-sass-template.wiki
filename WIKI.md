# Setup

# Versions
* MySQL
5.7.23-0ubuntu0.16.04.1

* Mediawiki
1.31.0

* Math
3.0.0


## LocalSettings.php
### Math
* wfLoadExtension( 'Math' );

### Edit or Render mode
* $wgScriptPath = "/mediawiki";
* $wgArticlePath = "/w/$1";

