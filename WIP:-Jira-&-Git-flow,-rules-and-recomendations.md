# SciNote development flow

## Git Branches

### Master
Master branch is the bleeding edge branch and should be treated as unstable. However each version tag can be treated as stable.

### Feature branches
It's highly recomended you create a feature branch either on ticket or epic level. 

## Git namning conventions

### Feature branch naming
Feature branch should consist of your initials, ticket number and (optional) short description.
_For example: __mm-SCI-123-implementing-crypto___

### Commit messages
At least one of the commits should have the ticket number in the desription. This helps with JIRA hooks. At this point we're not squashing the commits.

### Pull requests
Pull request should be named the same as ticket title. Additionally the description should include the following:
- link to jira ticket
- sentece or two about what was done
- some background (optional)
- todo(optional)

You should also add a label to your pull request.
_Todo @luka: please explain the meaning of each label_

## Typical workflow

1. Choose a ticket from sprint backlog [JIRA]
2. Assign it to yourself [JIRA]
3. Develop 
4. Commit and push
5. Open pull request [GITHUB]
6. (Gitlab only) move your ticket to 'Ready for merge' column [JIRA]
7. Wait for code review
8. Have a vigorous debate with your reviwer
9. 8. Merge when reviewer approved you PR (don't forget to check if all checks are passed)
10. Ticket will be magically moved to 'ready for release' column (actually by Github webhook, no magic really there)