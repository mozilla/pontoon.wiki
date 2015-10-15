## HIGH PRIORITY

##### User privileges
- https://bugzilla.mozilla.org/show_bug.cgi?id=952488
- Locale-based permissions.
  - Make can_translate permission limited to an individual locale.
- We need to create a new level of users (locale module owners), that can also give other users permission to accept/localize/commit for a specific locale.

##### Batch operations
- https://bugzilla.mozilla.org/show_bug.cgi?id=983096
- Added to sidebar
- Approve all translations
- Delete all translations
- Replace keyword with another word

##### Add Filters to project-wide search
- https://bugzilla.mozilla.org/show_bug.cgi?id=1215109

##### User notifications
- https://bugzilla.mozilla.org/show_bug.cgi?id=983092
- Show notifications in the profile menu and profile/contributor page.
- Automatically send notifications when new strings are available to project translators. [DEFERRED]
- Allow admins to send notifications manually.
- Subscribe users to projects when they submit a translation
- Have opt out checkbox on profile page for email messages.

## LOWER PRIORITY

##### Implement Persona replacement
- Consider Mozilla LDAP and Firefox Accounts (via OAuth).
- Keep email as unique user identifier: allows us to get in touch with people, which is important.

##### Optimize translation memory calculations
- [Translation memory requests](https://github.com/mozilla/pontoon/blob/d51c54c436326e46bbf9b6c93f5a7d64e3247ac8/pontoon/base/views.py#L774) should be optimized.
- [PostgreSQL Levenshtein implementation](http://www.postgresql.org/docs/9.1/static/fuzzystrmatch.html) might help with that.

##### Make front page un-editable
- Lock front page for editing, but allow the frontend to let users demo editing.
- May require new error messages for when a page is locked down.

##### In-place Firefox OS localization
- To load Firefox OS apps, we create DOM fragments ([l12y-data](https://github.com/Pike/l12y-data) [l12y-render](https://github.com/Pike/l12y-render)).
- Match l10n resourcesin Firefox OS apps with l10n resources in l10n repository.
- Add management command for creating subpages for each app DOM fragment.

##### Make first user created in the database admin
- To simplify Pontoon setup for developers.
- Or figure out replacement solution the [current one](https://bugzilla.mozilla.org/show_bug.cgi?id=1011413#c0).

## DONE

##### Add support for XLIFF
- Needed to localize Firefox for iOS.

##### Basic L20n support
- [L20n](http://l20n.org) is the new l10n platform by Mozilla with new file format.
- It will be used soon for Firefox OS localization, but with limited format support.
- Resources: [requirements](https://groups.google.com/forum/#!topic/mozilla.tools.l10n/C1dlEaG-OKA), [parser and serializer](https://github.com/l20n/python-l20n/).
- [UI ideas](http://labs.braniecki.net/l10n-tool/) for advanced (not yet required) L20n features.

##### Conflict resolution for all VCSes
- https://bugzilla.mozilla.org/show_bug.cgi?id=1178874

##### Optimize sync_projects.py
- Only commit project-locale pairs with translations or VCS changed since last cycle.

##### Add project-wide operations
- https://bugzilla.mozilla.org/show_bug.cgi?id=1178880
- As opposed to resource-wide operations available in sidebar, like [search](https://github.com/mozilla/pontoon/issues/38).
- Create new project dashboard with simple pre-existing stats and a search bar.
- Model after verbatim project landing page.

##### Project and locale specific leaderboard
https://bugzilla.mozilla.org/show_bug.cgi?id=1206779
- Same as general [leaderboard](https://pontoon.mozilla.org/contributors/), but project- and locale-specific.
- Should be available on [project](https://pontoon.mozilla.org/projects/pontoon-intro/) and [locale](https://pontoon.mozilla.org/sl/) landing pages.
