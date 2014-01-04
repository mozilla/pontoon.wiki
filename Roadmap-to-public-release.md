What needs to be done before we release Pontoon 1.0? Short answer: we want to be able to localize [a simple project](http://whatcanidoformozilla.org/) with existing Mozilla infrastructure (repositories) and contributors (permissions). Long answer: this document.

### Repositories [Ratnadeep]
* ~~Store [the simple project](http://whatcanidoformozilla.org/) in VCS.~~
* Update from VCS as frequently as possible by a [cronjob](https://github.com/jsocol/django-cronjobs). Resolve conflicts by silently allowing upstream to win.
* SVN (+ Transifex): remove obsolete entities from the DB when updating.

### Admin [mathjazz]
* ~~Add repository type field (HG, SVN, Transifex, etc.).~~
* ~~Add l10n-format field to allow various VCS-type and l10n-format combinations (e.g. HG repos with .po files).~~
* On update:
 * If successul: save new data to project.
 * If repo URL changes: warn and if confirmed: delete old repo and clone/checkout.
```
client.exception_style = 1
for message, code in e.args[1]:
    log.debug(code)
```

### Permissions [mathjazz]
* ~~Permission to localize is granted only to members of Mozillians l10n group, based on [Mozillians API](https://wiki.mozilla.org/Mozillians/API-Specification/List_Users/). Also store user's full name.~~

### Bugfixes [mathjazz]
* [Mixed content blocking](https://blog.mozilla.org/security/2013/05/16/mixed-content-blocking-in-firefox-aurora/) prevents projects on HTTP to load.
* ~~Editing in advanced mode is not possible (textarea never gets focus).~~
