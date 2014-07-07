## General

* All UI strings should be added to the `_locales` descriptors (e.g.
  [_locales/en/messages.json][en]) and retrieved using the `i18n` service
* Set up your editor to use the provided settings:
    * [.jshintrc][]
    * [.editorconfig][]
    * [.jsbeautifyrc][]
* Prefer `for` over `forEach`
* Use short but descriptive variable names, e.g. `user` not `u`

[en]: /eHealthAfrica/LMIS-Chrome/blob/develop/app/_locales/en/messages.json
[angular-translate]: http://angular-translate.github.io
[.jshintrc]: /eHealthAfrica/LMIS-Chrome/blob/develop/.jshintrc
[.editorconfig]: /eHealthAfrica/LMIS-Chrome/blob/develop/.editorconfig
[.jsbeautifyrc]: /eHealthAfrica/LMIS-Chrome/blob/develop/.jsbeautifyrc

## Angular

Refer to [mgechev/angularjs-style-guide][] to begin with, then:

* Use `angular.service` over `angular.factory` *unless* the service needs to
  return a primitive or a function

[mgechev/angularjs-style-guide]: https://github.com/mgechev/angularjs-style-guide
