## Development 

This mono repo uses NPM workspaces set to pull in any package in the `packages` folder. 

There is a branch and travis matrix for each package to report build statuses for individual packages. 

When develpoing, work on the branch for the specific package. 
- [ ] Checkout branch 
- [ ] Merge master 
- [ ] Perform work 
- [ ] Commit branch 
- [ ] Checklist before merging into master 
  - [ ] Build 
  - [ ] Run tests and coverage 
  - [ ] Check package readme, changelog, and package.json version 
  - [ ] Check root readme, changelog, and package.json version 
  - [ ] Publish new packages and update dependent packages
  - [ ] Check in and update root package version
- [ ] Merge back into master 
- [ ] Add release to git (add changelog notes for the specific release) 


## Adding a package 
When adding a package, make sure to update the travis-ci matrix and add the package to the root README file. 

Make sure to copy needed settings to both the package.json and tsconfig.json files. 
