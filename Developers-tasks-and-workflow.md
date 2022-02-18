# Developers tasks

1. Fix the assigned issues following the priority tasks.
2. Report on Github the bugs found with their corresponding tags.
3. Review PRs first thing on the morning.
4. Comment and share information about the tasks status on Github or chat.
5. Ensure clean code and healthy tests.
6. Follow the requested actions on chat.
6. Keep an understandable environment using the proper tags and projects.

# Workflows
## How to report an issue:

1. Ensure the bug is on `master` and not in other branches.
2. Ensure there's no duplicate issue or related issue where it can be added.
3. Set a concrete and short title easy to understand.
4. Write an understandable description; complement it with video if necessary.
5. If necessary, share the steps of how to reproduce it.
6. Link to other issues/PRs if it has any relation.
7. Tag it and assign it; if there are doubts about it, comment on chat after create the issue.
8. Add `code editor` if it can help on identifying the bug.
9. Add a brief of how to fix it in case we've got any idea.

## How to fix an issue:

1. Before starting the fix of any issue, is important to check no other actions are required; for example, some changes requested on a PR pushed before.
2. Find an assigned issue and sort it by priority. The priority can be set by the tag or by the order into the respective project.
3. Create a branch from master with the name `issue-#${number of the issue}`
4. Fix the issue. In case of struggling or experiencing any situation push the branch as a drafted PR and expose the issues/blocks found, that way the rest of devs can help out with it; also tag with "Need Code Help - Code Hinting" tag.
5. Please, use a great description on the commits. **Few and good documented commits** help a lot when need to debug or understand the reason why that code is there, and furthermore when the implementation was done much time ago.
6. When the issue is fixed, create a PR or make it reviewable if it's a draft.

## How to make a PR:

1. Add the corresponding title following this structure: `Issue ${number of the issue} - ${short title about the PR}`
2. Add on the description a first like with the keyword `fixes`. Example `Fixes ${number of one issue} and fixes ${number of other issue}`. This way Github will automatically link the PR to the issue/s, and will move automatically the state of the issue on any project.
3. Add on the description the actions implemented. Is easy to do it if the commits have been done in order and organized.
4. Add on the description the steps to follow to test and the changes we should find on back/front.
5. Add on the description any note to consider, action to do (for example, reset DB or SC) or future issues derivate from the current implementation.
6. If you figure out that the implementation will need new e2e tests or to modify any, add it into the description and tag Alejandro to have it in mind. 
7. Add reviewers and assign it. Also add the necessary tags.

## How to review a PR:

The review of the PRs is done in 4 fases relative to its states represented on the corresponding tags:
1. Back/front testing: first round of testing where front and back/editor are tested. No code is tested. 
2. Pre-code test: first round of code testing before an intensive review. Please read the code carefully to see if you can spot any possible bugs/problems.
3. Final code testing: last and detailed review of the code done by Svitlana or Josh.
4. Test review (optional): when tests hasn't been update and need a last look before updating them.

Some notes about reviewing a PR:
1. No need to reduce or to save time reviewing the PR, fast and good are not normally synonyms; be detailed and spend as much time as necessary. Every bug we prevent on merging into master means lots of time after. Preventing bugs is even more productive than fixing them 👍 
2. Read and understand the issue the PR is aiming to fix and the comments of the issue/PR. Understand the context will help to know what to test and what we should be expecting its fix.
3. Hummer style: test deep, break and look for every combination of situations.
4. Onces finished, ensure the correct tag related to the PR state is set.


