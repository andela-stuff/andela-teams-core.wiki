This document contains other relevant details that may not properly fit into any available category.

## Postgres Error After Installation

If your Postgres installer doesn't create a default user:
https://stackoverflow.com/questions/17633422/psql-fatal-database-user-does-not-exist

## Pivotal Tracker <> Github Integration

https://pivotaltracker.com/blog/trackers-new-and-improved-integration-with-github

## Slack <> (Pivotal Tracker, Github, ...)

https://sparksolutions.co/2016/01/slack-integrations-guide-github-pivotal-tracker-circle-ci-heroku-rollbar/

## Git and File-Renaming

If you rename a file by simply changing its case, git may fail to recognize this change. For instance, if you rename `Team.js` to `team.js`, git may still keep that file as `Team.js`. This may not be a problem on Windows and Mac but will lead to issues on Linux, and Linux-based environments like Heroku, Travis CI, Circle CI.

There are many ways to solve this issue, including renaming the file to something really different (not just of a different case), committing the change, then renaming the file again to what you really want, and committing again.

For more info see https://stackoverflow.com/questions/10523849/changing-capitalization-of-filenames-in-git.

One of my favorite answers is:
* Move all files outside of the directory to let's say the Desktop.
* Do a `git add . -A` to remove all files.
* Rename all files on the Desktop to the proper capitalization.
* Move all the files back to the original directory.
* Do a `git add .` git should see that the files are renamed.
