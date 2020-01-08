Development of a bug fix of a new feature should _always_ start from an issue, either a bug report or an enhancement request. Each issue should be addressed individually.

We use [zenhub](http://zenhub.io) to track progress, so you should install the zenhub plugin for your browser.

To address an issue follow these steps:

1. Select an issue, e.g., #4711 "Add priority and to FTA" to work on
2. Move the issue to 'in progress'
3. Create a branch based on the latest master. The branch name should start with the issue number and add a couple of words that describe what is developed on this branch, e.g., "4711_priority_and." Try to be descriptive! "4711_fix" is **not** a good branch name. Remember that there are 10s of active branches.<p>
If you have write access to the OSATE repository create the branch there and not in a fork. This allows us to add commits to the PR if necessary.
4. Unless the issue is related to the UI you must create a JUnit test.
5. When you are done with development on the branch, create a pull request. In the PR do the following:
   1. In the description put the line "fixes #4711" (not "fixes issue #4711," etc, see https://help.github.com/en/github/managing-your-work-on-github/closing-issues-using-keywords for valid keywords). This will automatically close the issue when the PR is merged. It will also add a link to this PR to the fixed issue.
   2. You do **not** need to add a comment like "will be fixed by merging PR #xxx" to the issue.
   3. Connect the PR to the (correct!) issue (zenhub functionality). This moves the issue and PR together on the zenhub kanban board to the Review/QA column. If you accidentally connect the wrong issue, e.g., #4712 instead of #4711, to your PR you can change it, but make sure you put issue #4712 back in the correct column, e.g., Backlog or Next.  
6. If you know who should review your PR, request a review in the UI. Github then sends a notification to the reviewer.

If an issue requires another issue to be fixed first use a zenhub dependency to indicate this. Similarly, if your PR requires another PR to be merged add a dependency to your PR.

after merging a PR, delete the PR branch. This can be done via github's UI.