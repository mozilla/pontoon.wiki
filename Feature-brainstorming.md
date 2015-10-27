We would like to collect all the ideas for feature enhancements of Pontoon in a single place. If you have ideas for features not listed here, please add them below. Include any references to more detailed implementation ideas.

Crowdsourcing
-------------
* When you open a website and Pontoon has it's translation to your language, we could just load it and retranslate the page.
* That could end up as a separate extension allowing people to get pages translated by others.
* Something like universal subtitles for websites. 

Feedback collector
------------------
* Similar to those small vertical tabs that ask for feedback on certain websites, I can imagine an interface that users can use to submit feedback about copy and translations on the page they're currently viewing.
* Example flow:  click the "feedback" tab, select the DOM element that you want to give feedback on, type the description of the issue ("a typo") or a suggestion for a new translation, hit submit.  Behind the scenes, a request to Pontoon API is made and a new suggestion is recorded.


In-place Firefox OS localization
--------------------------------
To load Firefox OS apps, we create DOM fragments ([l12y-data](https://github.com/Pike/l12y-data) [l12y-render](https://github.com/Pike/l12y-render)).
- Match l10n resourcesin Firefox OS apps with l10n resources in l10n repository.
- Add management command for creating subpages for each app DOM fragment.
