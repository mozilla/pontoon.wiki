What needs to be done before we release Pontoon 1.0? Short answer: we want to be able to localize a sample project with existing Mozilla infrastructure (repositories) and contributors (permissions). Long answer: this document.

* [Mixed content blocking](https://blog.mozilla.org/security/2013/05/16/mixed-content-blocking-in-firefox-aurora/) prevents projects on HTTP to load.
* Update from VCS as frequently as possible by a [cronjob](https://github.com/jsocol/django-cronjobs). Resolve conflicts by silently allowing upstream to win.
* On update:
 * Remove obsolete entities from the DB.
 * If successul: save new data to project.
```
client.exception_style = 1
for message, code in e.args[1]:
    log.debug(code)
```
