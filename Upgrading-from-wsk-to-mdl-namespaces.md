As part of our launch, we needed to introduce a breaking set of changes which renamed our namespaces to drop "wsk", "Web Starter Kit" etc in the codebase. These changes:

* Replaced `wsk` with `mdl`
* Replaced `web-starter-kit` with `material-design-lite`
* Replaced `Web Starter Kit` with `Material Design Lite`
* Replaced `Web <strong>Starter Kit</strong>` with `<strong>Material Design</strong> Lite`
* Renamed src/wskComponentHandler.js to src/mdlComponentHandler.js

We used a combination of the Node [replace](http://npmjs.org/package/replace) module and Bash for these changes, which you can reuse below.

```sh
npm install -g replace
replace 'wsk' 'mdl' . -r --exclude="/.git,node_modules"
replace 'web-starter-kit' 'material-design-lite' . -r --exclude="/.git,node_modules"
replace 'Web Starter Kit' 'Material Design Lite' . -r --exclude="/.git,node_modules"
replace 'Web <strong>Starter Kit</strong>' '<strong>Material Design</strong> Lite' . -r --exclude="/.git,node_modules"
mv src/wskComponentHandler.js src/mdlComponentHandler.js
```