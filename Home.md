Welcome to the v12-geckos-team-01 wiki!

## T³ ~ Task Time Tracker
 Track, Categorize, Comment, and Visualize how you spend your time.


1) Git Workflow:
> A three-level hierarchy of branches is created, through which changes are promoted.
> - **Working branches:** Individual branches created by each developer when they are working on changes and bug fixes. There are 4 basic types of branches: bug, feature, refactor, and style. For example: feature/course-review. Consult the wiki for more details and examples.
> - **Development:** Reflects the code for the next release. Developers work in working branches, which are then pulled into this branch. All code pulled into this branch must be tested and undergo peer review as part of the PR process.
> - **Master:** Only updated from the development branch Pull Requests. This branch always reflects the current production release that is seen by live users.
(Source:(One possible Git Workflow)[https://chingu.gitbook.io/chingu-voyage-handbook/cohort-resources/hard-skills/git-+-github-resources])

I created a Development branch 'develop' and added the create react app init commit. From now on though all commits to that branch should be done through pushing up your working branch which should start with one of four possible prefixes: bug-*, feature-*, refactor-*, and style-*.

so i believe the workflow will look like this:

```
$ git pull origin develop
$ git checkout develop
$ git checkout -b feature-navbar
$ git commit -m "creates navbar component"
... many more commits
$ git push -u origin feature-navbar
```

and then you would pull request feature-navbar -> develop when it is done and then at least 2 people review it before it gets merged.

** I believe I have setup up branch projection rules for master & develop branch to prevent us from accidentally committing to those branches (settings -> branches -> rules) 