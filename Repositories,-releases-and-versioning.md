## Repositories
Maxi will have 2 repositories: a private one and a public one. Maxi dev team will work on the private repository, and once a release version will be ready, it will be merged into the public repository, either creating a PR or directly merging it.
## Versioning releases
The versioning format will come with at least 3 numbers (`x.x.x`) and possibly some letters to determine the version. For the private beta, we'll use the `0.x.x`; for the public beta released on wp.org will use from `1.0.0`, the `1.5.0` will be the official launch version. Also, for the pre-release versions, we are going to use RC (Release Candidate) nomenclature.
#### Release and update strategy
In order to prevent possible breakdowns on our sites or creators sites, we need to follow next steps to protect the updates:
1.  `e2e-tests` on MaxiBlocks should prevent functional errors on the components. These tests are automatically run when merging to master.
2.  `Pattern tests` should be run before releasing any update. It will return the code (attributes, HTML and styles) and screenshots differences.
3.  Tests on our staging site while library dev team works on it
4.  Icon and SC tests should be run before releasing the new update

So, the steps for a new release will be:
1.  Create a pre-release package (RC) with the changelog. 
2.  Run Pattern tests comparing the current released version with the pre-released one.
3.  Run the Icon and SC tests to ensure all works correct.
4.  Creators will have the chance to test on their locals also, always under their own responsibility (maybe we can have a pre-release group of creators).
5.  Test in our own staging site
6.  Release the new version of Maxi Blocks. 
(In case some of these steps fail, we are going to fix the issues and start the cycle again with a new RC version)

## Planning versions
In order to plan the future releases, we are going to use Github Milestones to create achievements we want for every version. We can plan on long term using this method. For the moment, we are not going to set deadlines on it. These milestones are related with the [MaxiBlocks roadmap](https://maxiblocks.nolt.io/roadmap). Also, will help on creating the *version changelog*.
## Changelog
Every version will come with a changelog on the release; for it, we can split the implementations in different categories.
