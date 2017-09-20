# Code review in GitHub

GitHub offers a light-weight code review functionality as part of pull requests. Try the complete code review workflow on a simple example. 

To make this smooth, you should work in pairs. If you are completing the exercises in a lab session, then work with the person next to you. If you are completing the exercises from home, then you could work with one of your team members from the home assignment. Each of you should complete these exercises, once as a developer making a fix [DEV], and once as a reviewer [REV].

1. [DEV] Use the _json-simple_ project from the static analysis exercise (or an other small Java project available as a public repository under your account).
1. [DEV] Invite the person you are working with as a _collaborator_ to your repository.
1. [DEV] Create a _new branch_ called `fix`.
1. [DEV] Fix a small bug found by one of the static analysis tools, then commit and _push your changes_.
1. [DEV] __Open a pull request__ with the new commit, and assign it to the other person.
1. [REV] Inspect the pull request of the other person.
1. [REV] Go to the __Files changed__ tab and __Start a review__.
1. [REV] Add comments to specific __source lines__ identifying problems or suggesting changes.
1. [REV] After adding the comments you can submit your review with the button in the top right corner and select __Reqest changes__.
1. [DEV] Make changes according to the review and add a new commit to the ongoing pull request.
1. [REV] If the commit solves the problem, then __Approve__ the review.
1. [DEV] __Merge__ that pull request into the master branch.

**CHECK**: create a screenshot about the review part of the pull request.

For more information see [Reviewing changes in pull requests](https://help.github.com/articles/reviewing-changes-in-pull-requests/).