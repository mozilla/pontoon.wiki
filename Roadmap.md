##### Add support for XLIFF
- Needed to localize Firefox for iOS

##### Use of PostgreSQL Levenshtein function
- Might speed up translation memory requests
- Resources: http://www.postgresql.org/docs/9.1/static/fuzzystrmatch.html

##### Project and locale specific leaderboard
- Same as https://pontoon.mozilla.org/contributors/, but project- and locale-specific
- Should be available on project and locale landing pages

##### Optimize commit_projects.py
- Only commit project-locale pairs with translations changed since last commit

##### Make first user in the database admin
- To simplify Pontoon setup

##### User notifications
- https://bugzilla.mozilla.org/show_bug.cgi?id=983092

##### Filters and batch operations
- https://bugzilla.mozilla.org/show_bug.cgi?id=983096

##### User privileges
- https://bugzilla.mozilla.org/show_bug.cgi?id=952488

##### Project-wide operations
- As opposed to resource-wide available in sidebar
- Stats, search, filter unreviewed suggestions and recent translations
- Maybe: pre-fill from translation memory as fuzzy

##### Basic L20n support
- Required format features: https://groups.google.com/forum/#!topic/mozilla.tools.l10n/C1dlEaG-OKA
- UI ideas: http://labs.braniecki.net/l10n-tool/

##### In-place Firefox OS localization
- https://github.com/Pike/l12y-data
- https://github.com/Pike/l12y-render
- Find a way to match gaia apps with l10n resources
- Management command for creating subpages?
