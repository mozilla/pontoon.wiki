##### Add support for XLIFF
- Needed to localize Firefox for iOS.

##### Optimize translation memory calculations
- [Translation memory requests](https://github.com/mozilla/pontoon/blob/d51c54c436326e46bbf9b6c93f5a7d64e3247ac8/pontoon/base/views.py#L774) should be optimized.
- [PostgreSQL Levenshtein implementation](http://www.postgresql.org/docs/9.1/static/fuzzystrmatch.html) might help with that.

##### Project and locale specific leaderboard
- Same as general [leaderboard](https://pontoon.mozilla.org/contributors/), but project- and locale-specific.
- Should be available on [project](https://pontoon.mozilla.org/projects/pontoon-intro/) and [locale](https://pontoon.mozilla.org/sl/) landing pages.

##### Optimize commit_projects.py
- Only commit project-locale pairs with translations changed since last commit.

##### User notifications
- https://bugzilla.mozilla.org/show_bug.cgi?id=983092

##### Filters and batch operations
- https://bugzilla.mozilla.org/show_bug.cgi?id=983096

##### User privileges
- https://bugzilla.mozilla.org/show_bug.cgi?id=952488

##### Add project-wide operations
- As opposed to resource-wide operations available in sidebar.
- Stats, search, filter unreviewed suggestions and recent translations
- Maybe: pre-fill from translation memory as fuzzy

##### Basic L20n support
- L20n is the new l10n platform by Mozilla with new file format.
- It will be used soon for Firefox OS localization, but with limited format support.
- We need to add support for the [required format features, parser and serializer are available](https://groups.google.com/forum/#!topic/mozilla.tools.l10n/C1dlEaG-OKA).
- [UI ideas](http://labs.braniecki.net/l10n-tool/).

##### In-place Firefox OS localization
- https://github.com/Pike/l12y-data
- https://github.com/Pike/l12y-render
- Find a way to match gaia apps with l10n resources
- Management command for creating subpages?

##### Make first user created in the database admin
- To simplify Pontoon setup for developers.
- Or figure out replacement solution the [current one](https://bugzilla.mozilla.org/show_bug.cgi?id=1011413#c0).