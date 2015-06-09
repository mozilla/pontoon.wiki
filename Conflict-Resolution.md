# Problem
Pontoon doesn't currently do any conflict resolution; if someone commits strings directly to version control, Pontoon will overwrite them. This also crops up when two instances of Pontoon are pointing to the same repo (such as the staging and production Heroku instances, which used to both point at mozilla/pontoon-intro). Both instances get in a commit war as each overwrites the other.

# Why?
Pontoon stores the entire state of a project's strings in its database. When Pontoon commits its strings to VCS, it exports the database into language files and then commits them (if there are no changes, the commit for that locale fails or shows no changes).

When someone commits directly to version control, those changes don't hit the database before Pontoon commits its language files, meaning that Pontoon will overwrite the changes made.

# Possible Solutions

## Store Changes
Instead of exporting the database into language files, whenever someone makes a change that would affect the language files (approving or deleting strings), store that as a `Modification`. When running the automated commit job, start by downloading the latest version of the language files and reading them. Then go through each `Modification` and make the change to the required language file. Once done, save the language file back out and commit them.

This way, external edits are preserved, but a string is both changed externally and changed by Pontoon, Pontoon's change takes precedence. Conflicts in VCS are avoided as we start off by downloading the latest revision, and if we still hit a conflict we can just try again after a short delay (and eventually fail and email an admin if we continually fail to commit).

A possible simplistic `Modification` implementation may look something like:

```python
class Modification(models.Model):
    DELETE = 0
    APPROVE = 1

    user = models.ForeignKey(User)
    entity = models.ForeignKey(Entity)
    translation = models.ForeignKey(Translation)
    action = models.IntegerField(choices=[(DELETE, 'DELETE'), (APPROVE, 'APPROVE')])

    def perform(self):
        if self.action == self.DELETE:
            # Delete translation
        else if self.action == self.APPROVE:
            # Approve translation
```