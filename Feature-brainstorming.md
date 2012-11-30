We would like to collect all the ideas for feature enhancements of Pontoon in a single place. If you have ideas for features not listed here, please add them below. Include any references to more detailed implementation ideas.

Admin permissions change
------------------------
* Every user should be able to add projects and manage his own projects.
* Privileged users should be able to manage all projects.
* Use home.html instead of admin.html, with Add project at the bottom and edit button for projects user can manage.
* Also display user created projects without entities, but show admin on click.

User notifications
------------------
* Notify users about new strings, updated strings, etc. 
* Show notifications in the UI.
* Send notifications via email (Persona).

Implement Sandstone design
--------------------------
* http://www.mozilla.org/en-US/styleguide/
* https://assets.mozillalabs.com/
* TabZilla: https://github.com/debloper/tabzilla
* Responsive design

Glossary & spellchecker
-----------------------
* http://www.frenchmozilla.fr/transvision/
* Checking for multiple blanks in the translation.
* Checking for extra blanks at the end and at the beginning.
* Checking for missing or wrong (ending) interpunction – we keep forgetting terminal periods for instance.

Filters and batch operations
----------------------------
The prospect here is to streamline the triage of incoming contributions. This may need to scale up pretty badly, say 1000s of contributions with a signal to noise ratio in the % scale.
* Maintaining control over who localized what and when will be useful together with batch operations.
* We should make it easy to show all suggestions made by one guy or remove everything that the other guy did, because it’s spam.
* Checking for target = source.

Send e-mails to admins
----------------------
* http://david.feinzeig.com/blog/2012/02/18/tips-for-creating-404-page-not-found-and-500-server-error-templates-in-django-plus-configuring-email-alerts/
* http://stackoverflow.com/questions/6914687/django-sending-email
* https://docs.djangoproject.com/en/1.4/topics/email/

Pontoon HTML tag
----------------
* Identifying strings is still not perfect: https://github.com/mathjazz/pontoon/commit/7fefc6e2baab8bb174736d996015972bc823cd5f
* Investigate the use of <pontoon> tag?
* Resources: http://horv.at/blog/implementing-hooks/

Crowdsourcing
-------------
* When you open a website and Pontoon has it's translation to your language, we could just load it and retranslate the page.
* That could end up as a separate extension allowing people to get pages translated by others.
* Something like universal subtitles for websites. 

Feedback collector
------------------
* Similar to those small vertical tabs that ask for feedback on certain websites, I can imagine an interface that users can use to submit feedback about copy and translations on the page they're currently viewing.
* Example flow:  click the "feedback" tab, select the DOM element that you want to give feedback on, type the description of the issue ("a typo") or a suggestion for a new translation, hit submit.  Behind the scenes, a request to Pontoon API is made and a new suggestion is recorded.

Apply Pontoon to the Open Web Apps development template generator
-----------------------------------------------------------------
* This should probably be implemented as a hook.
* https://wiki.mozilla.org/Apps/Mortar
* https://github.com/mozilla/mortar

Verbatim integration
--------------------
* Similar to Transifex. API is being implemented...

Save vanilla sites translations to Transifex
--------------------------------------------
* Transifex API allows creating new projects: http://help.transifex.com/features/api/index.html#projects
* Save non-hooks-powered sites as Transifex projects.
