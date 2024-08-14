## General Notes


## Versions
* Change version: `npm version 1.0.0` (replace 1.0.0 with your version)
* Get version: `npm pkg get version`   &ensp; // "1.0.0"
    * Remove "" from version output: `version=npm pkg get version | tr -d '"'`   &ensp; // 1.0.0
    * Convert to short version: `${version%.*}`   &ensp; // 1.0

