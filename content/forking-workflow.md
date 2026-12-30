# How to contribute changes to repositories that belong to others

In this episode we prepare you to suggest and contribute changes to
repositories that belong to others. These might be open source projects that
you use in your work.

We will see how Git and services like GitHub or GitLab can be used to suggest
modification without having to ask for write access to the repository and
accept modifications without having to grant write access to others.


## Exercise

::::::{prereq} Exercise preparation
:::::{tabs}
  ::::{tab} Part of team/exercise room

  **Maintainer (team lead)**:
  - Create an exercise repository
    called `forking-workflow-exercise` by
    [generating from a template](https://help.github.com/en/articles/creating-a-repository-from-a-template)
    using this template: <https://github.com/coderefinery/recipe-book-template>.
  - In this case we **do not add collaborators** to the repository (this is the point of this example).
  - Share the link to the newly created repository with your group.

  **Learners in exercise team**: Fork the newly created repository (not the
  "coderefinery" one) and then **clone your fork** (if you wish to work locally).
  ::::

  ::::{tab} Following on your own
  The instructors are the **maintainers**.  All watchers are
  **collaborators**.

  We create(d) these the day before hopefully.  **Choose only one to
  work with**:
  - Not recorded:
    <https://github.com/cr-workshop-exercises/forking-workflow-exercise> (this
    will not be shown on stream or recorded in our videos, but is public on
    the internet until it is deleted)
  - Recorded:
    <https://github.com/cr-workshop-exercises/forking-workflow-exercise-recorded>
    (this will be shown on stream and recorded, **your username and comments
    may appear in the recorded video on YouTube**)

  Here we don't need your GitHub usernames because the point of this exercise
  is to show that we can collaborate without granting write permissions.

  Learners following on their own: Fork one of these two repositories
  and then **clone your fork** to your computer (if you wish to work locally).
  ::::
:::::

:::{warning} Check your repository URL before forking or opening issues
Verify that the upstream repository URL in your browser does **not** contain
`template`. Do **not** fork `coderefinery/recipe-book-template` or open
issues or pull requests there — it is only the template used to generate
exercise repositories. Always fork and target the exercise repository shared
by your maintainer or one of the `cr-workshop-exercises` repositories above.
:::
::::::

:::{exercise} Exercise: Contributing via the forking workflow (25 min)

**Technical requirements**:
- If you create the commits locally: [Being able to authenticate to GitHub](https://coderefinery.github.io/installation/ssh/)

**What is familiar** from the previous episodes:
- Forking a repository ([previous lesson](https://coderefinery.github.io/git-intro/browsing/))
- Creating a branch ([previous lesson](https://coderefinery.github.io/git-intro/commits/))
- Committing a change on the new branch ([previous lesson](https://coderefinery.github.io/git-intro/commits/))
- Opening and merging pull requests ([previous lesson](https://coderefinery.github.io/git-intro/merging/))

**What will be new** in this exercise:
- Opening a pull request towards the upstream repository.
- Pull requests can be coupled with automated testing.
- Learning that your fork can get out of date.
- After the pull requests are merged, updating your fork with the changes.
- Learn how to approach other people's repositories with ideas, changes, and requests.

**Exercise tasks**:
1. Open an issue in the upstream exercise repository (verify that its URL does
   **not** contain `template`) where you describe the change you want to make.
   Take note of the issue number.
1. Create a new branch in your fork of the repository.
1. Make a change to the recipe book on the new branch and in the commit cross-reference the issue you opened.
   See the walk-through below for how to do this.
1. Open a pull request towards the upstream exercise repository (confirm that
   the base repository URL does **not** contain `template`).
1. Team leaders will merge the pull requests. For individual participants, the
   instructors and workshop organizers will review and merge the pull requests.
   During the review, pay attention to the automated test step (here for
   demonstration purposes, we test whether the recipe contains an ingredients
   and an instructions sections).
1. After few pull requests are merged, update your fork with the changes.
1. Check that in your fork you can see changes from other people's pull requests.
:::


## Help and discussion


### Help! I don't have permissions to push my local changes

Maybe you see an error like this one:
```text
Please make sure you have the correct access rights
and the repository exists.
```

Or like this one:
```text
failed to push some refs to cr-workshop-exercises/forking-workflow-exercise.git
```

In this case you probably try to push the changes not to your fork but to the original repository
and in this exercise you do not have write access to the original repository.

The simpler solution is to clone again but this time your fork.

:::{solution} Recovery

But if you want to keep your local changes, you can change the remote URL to point to your fork.
Check where your remote points to with `git remote --verbose`.

It should look like this (replace `USER` with your GitHub username):
```console
$ git remote --verbose

origin	git@github.com:USER/forking-workflow-exercise.git (fetch)
origin	git@github.com:USER/forking-workflow-exercise.git (push)
```

It should **not** look like this:
```console
$ git remote --verbose

origin	git@github.com:cr-workshop-exercises/forking-workflow-exercise.git (fetch)
origin	git@github.com:cr-workshop-exercises/forking-workflow-exercise.git (push)
```

In this case you can adjust "origin" to point to your fork with:
```console
$ git remote set-url origin git@github.com:USER/forking-workflow-exercise.git
```
:::


### Opening a pull request towards the upstream repository

We have learned in the previous episode that pull requests are always from
branch to branch. But the branch can be in a different repository.

When you open a pull request in a fork, by default GitHub will suggest to
direct it towards the default branch of the upstream repository.

This can be changed and it should always be verified, but in this case this is
exactly what we want to do, from fork towards upstream:
:::{figure} img/forking-workflow/pull-request-form.png
:width: 100%
:class: with-border
:alt: GitHub Open a pull request comparison bar showing base repository cr-workshop-exercises/exercise (branch main) receiving changes from head repository bast/exercise (branch ice-cream), labeled Able to merge.
::::


### Pull requests can be coupled with automated testing

We added an automated test here just for fun and so that you see that this is
possible to do.

In this exercise, the test is silly. It will check whether the recipe contains
both an ingredients and an instructions section.

In this example the test failed:
:::{figure} img/forking-workflow/all-checks-failed.png
:width: 60%
:class: with-border
:alt: GitHub pull request checks box displaying All checks have failed next to Basic recipe checks / check (pull_request), with an arrow pointing to the Details link.
::::

Click on the "Details" link to see the details of the failed test:
:::{figure} img/forking-workflow/check-details.png
:width: 60%
:class: with-border
:alt: GitHub Actions workflow log for the failed check job showing python check_recipes.py exiting with code 1 and the error message File is missing an instructions section.
::::

**How can this be useful?**
- The project can define what kind of tests are expected to pass before a pull
  request can be merged.
- The reviewer can see the results of the tests, without having to run them
  locally.

**How does it work?**
- We added a GitHub Actions workflow
  to automatically run on each push or pull request towards the `main` branch.

What tests or steps can you imagine for your project to run automatically with
each pull request?


### How to update your fork with changes from upstream

This used to be difficult but now it is two mouse clicks:
Navigate to your fork and notice how GitHub tells you that your fork is behind.
In my case, it is 9 commits behind upstream. To fix this, click on "Sync fork"
and then "Update branch":
:::{figure} img/forking-workflow/sync-fork.png
:width: 80%
:class: with-border
:alt: GitHub fork page stating This branch is 9 commits behind cr-workshop-exercises/exercise:main, with the Sync fork dropdown open and arrows pointing to Sync fork and the Update branch button.
::::

After the update my "branch is up to date" with the upstream repository:
:::{figure} img/forking-workflow/fork-after-update.png
:width: 80%
:class: with-border
:alt: GitHub fork banner stating This branch is up to date with cr-workshop-exercises/exercise:main.
::::


### Connecting this exercise to real-world open-source workflows

The steps you just practiced with the recipe book are the same steps used to
contribute to open-source research software, scientific libraries, and
documentation repositories across GitHub, GitLab, and similar platforms:

1. **Check project guidelines and issues first**: Before coding, read the
   repository's `README`, `CONTRIBUTING.md`, and `CODE_OF_CONDUCT.md` (if
   present), and search existing issues to avoid duplicating work. Many
   projects tag approachable starter tasks with labels such as
   `good first issue` or `documentation`.
2. **Fork and work on a topic branch**: External contributors rarely have
   direct write access to an open-source repository. Forking gives you your own
   writable copy, and creating a dedicated branch for each change keeps
   unrelated contributions separate.
3. **Open a pull (or merge) request referencing the issue**: Point your pull
   request from your fork's branch to the upstream project's default branch,
   describe *what* changed and *why*, and link the related issue.
4. **Respond to automated checks and maintainer review**: Just like the recipe
   check in this exercise, real open-source repositories run continuous
   integration (CI) tests, linters, and documentation builds automatically on
   each pull request. Push follow-up commits to the same branch in your fork to
   address failing checks or review feedback.
5. **Sync your fork after merging**: Once your pull request is merged, sync
   your fork's default branch with upstream before branching off for your next
   contribution.

For more on open-source licenses, attribution, and sharing research software,
see the CodeRefinery
[Social coding](https://coderefinery.github.io/social-coding/) lesson.


### How to approach other people’s repositories with ideas, changes, and requests

**Contributing very minor changes**
- Clone or fork+clone repository
- Create a branch
- Commit and push change
- Open a pull request or merge request

**If you observe an issue and have an idea how to fix it**
- Open an issue in the repository you wish to contribute to
- Describe the problem
- If you have a suggestion on how to fix it, describe your suggestion
- Possibly **discuss and get feedback**
- If you are working on the fix, indicate it in the issue so that others know that somebody is working on it and who is working on it
- Submit your fix as pull request or merge request which references/closes the issue

:::{admonition} Motivation
- **Inform others about an observed problem**
- Make it clear whether this issue is up for grabs or already being worked on
:::

**If you have an idea for a new feature**
- Open an issue in the repository you wish to contribute to
- In the issue, write a short proposal for your suggested change or new feature
- Motivate why and how you wish to do this
- Also indicate where you are unsure and where you would like feedback
- **Discuss and get feedback before you code**
- Once you start coding, indicate that you are working on it
- Once you are done, submit your new feature as pull request or merge request which references/closes the issue/proposal

:::{admonition} Motivation
- **Get agreement and feedback before writing 5000 lines of code** which might be rejected
- If we later wonder why something was done, we have the issue/proposal as
  reference and can read up on the reasoning behind a code change
:::


## Summary

- This forking workflow lets you propose changes to repositories for
  which **you have no write access**.
- This is the way that much modern open-source software works.
- You can now contribute to any project you can view.
