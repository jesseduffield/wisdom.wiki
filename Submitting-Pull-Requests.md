Most dev teams have a code review process where another dev has to approve your code before it can be merged into the master branch. You may think that once your code is pushed to the feature branch and a corresponding Pull Request (PR) is submitted, your work is done. It is not.

## Read your own code first

Before even assigning reviewers you should read your own PR's changes as if you were a reviewer. This will help you catch silly mistakes like commented out code, and `console.log` calls. It will also give you a broader overview of your own changes, which might inspire some additional refactoring. As a reviewer, it's frustrating when you have to leave a comment telling your colleague to lose the stray `console.log` call. It's like cleaning somebody else's room for them!

## Put effort into the description

Your description should contain the following (not necessarily in the following order):
* link(s) to the issue/ticket that the PR relates to, if any
* link(s) to related PRs
* a description of what has changed
* a description of the motivation behind the change

Once the reviewer has read through your description, they shouldn't be too surprised by anything they come across in the diff of changes.

## Guide the reader through the changes

### Explain why you are making a change

Comments that elucidate the intention behind the code belong in the code base. Comments that explain the _motivation_ behind a _change_ in the code from one commit to the next (or one PR to the next) belong on the PR. Something like 'we're not batching this process because it's currently slow but because we anticipate it to get slower as our db grows' isn't really relevant within the codebase, but will be relevant to the person reviewing your code.

### Make copy/cut pastes explicit

There is nothing worse for a reviewer than reading and comprehending a huge block of code only to find that as you scroll down through a PR's changes, that huge block was simply cut and pasted from another file. If GitHub is displaying the addition before the removal, give the reviewer a heads up. If the removal comes first, and the addition is more than a flick of the scrollbar away, leave a comment saying you're just moving that code.

The far darker side of this coin is that if rather than cut and paste you _copy_ and paste a huge chunk of code, you'd better make that clear to the reviewer, because unlike with a cut-paste where the cut code is visible, the reviewer will only know that the code was copied by channeling their inner psychic powers. If you have copied a huge chunk of code without many modifications, that is a sign you need to DRY things up. If you are too lazy to do that, at least tell your colleagues that you're too lazy so that they can berate you for it on the review.

### Guide the reviewer through the code

You don't really have a say in the order in which changes appear, so if the top-to-bottom flow is awkward, leave some comments giving additional context where necessary.

If the diff is easier to view without whitespace then say so.

If the code is easiest to follow on a commit-by-commit basis, then say so.

The goal is to make it as easy as possible for the reviewer to make sense of your changes and the motivations behind them.

## Managing commits

### Lay off the force-pushing after assigning reviewers

I like to keep my commits clean so I do a lot of `git commit amend`'s. Once I've assigned reviewers however, I need to hold off the force-pushes so that it's easier for them to see which new commits I've added on the back of their feedback.

### Squash your commits

Before merging, you should clean up your commits before merging to master. You don't need to squash everything into one commit, but typically you shouldn't have more than two or three commits to merge in the end. You should never have code that gets added in one commit and then removed in another commit under the one PR, because it makes it harder for others to read through the git log when something goes wrong down the line.

## Vendor Lock-in

You may hesitate to commit (pun not intended) so heavily to Github, or any other git hosting service, given that if you switch services, the history of your PRs and all the contextual comments will be lost. You may instead want to keep all your comments within the git ecosystem system via commit messages and [git notes](https://git-scm.com/docs/git-notes). I don't have a strong opinion either way. If we get to a point where I can easily add comments to individual diff lines in a commit, with comment threads, and it's easy for me and everybody on my team to go back and understand why a particular change was made, then I'll advocate for that. But at the moment I don't believe that's a straightforward process outside of a particular vendor.