We would like to collect all the ideas for feature enhancements of Pontoon in a single place. If you have ideas for features not listed here, please add them below. Include any references to more detailed implementation ideas.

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

Save vanilla sites translations to Transifex
--------------------------------------------
* Transifex API allows creating new projects: http://help.transifex.com/features/api/index.html#projects
* Save non-hooks-powered sites as Transifex projects.
