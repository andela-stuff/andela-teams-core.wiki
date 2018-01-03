## Commit Message Convention

A commit message consists of a __header__, a __body__ and a __footer__, separated by a blank line.

Any line of the commit message cannot be longer than __100 characters!__ This allows the message to be easier to read on github as well as in various git tools.

`<type>(<scope>): <subject>`  
`<BLANK LINE>`  
`<body>`  
`<BLANK LINE>`  
`<footer>`

These rules are adopted from the [AngularJS commit convention](https://docs.google.com/document/d/1QrDFcIiPjSLDn3EL15IJygNPiHORgU1_OOAqWjiDU5Y/).

#### Message Header
-----

The message header is a single line that contains succinct description of the change containing a __type__, an optional __scope__ and a __subject__.

`<type>` This describes the kind of change that this commit is providing.

* feat (feature)
* fix (bug fix)
* docs (documentation)
* style (formatting, missing semi colons, …)
* refactor
* test (when adding missing tests)
* chore (maintain)

`<scope>` Scope can be anything specifying place of the commit change. For example __events, kafka, userModel, authorization, authentication, loginPage,__ etc...

`<subject>` This is a very short description of the change.

* use imperative, present tense: “change” not “changed” nor “changes”
* don't capitalize first letter
* no dot (.) at the end

#### Message Body
-----

* just as in `subject` use imperative, present tense: “change” not “changed” nor “changes”
* includes motivation for the change and contrasts with previous behavior

[http://365git.tumblr.com/post/3308646748/writing-git-commit-messages](http://365git.tumblr.com/post/3308646748/writing-git-commit-messages)  
[http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)


#### Message Footer
-----

Finished, fixed or delivered stories should be listed on a separate line in the footer prefixed with "Finishes", "Fixes" , or "Delivers" keyword like this:

`
[(Finishes|Fixes|Delivers) #TRACKER_STORY_ID]
`

#### Message Example
-----

```
feat(kafka): implement exactly once delivery

- ensure every event published to kafka is delivered exactly once
- implement error handling for failed delivery

[Delivers #130635935]
```