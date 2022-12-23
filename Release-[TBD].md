## Branches
Our branching strategy is very similar to GitFlow
* `master` branch has release commits. One commit - one release. Each release commit should be tagged with version `maj.min.patch`
* `beta` branch is for stabilization of ongoing release. We don't merge new features into `beta` branch - only bug fixes are acceptable. Hotfixes for already released software should be delivered to this branch as well.
* `develop` branch is a main branch for ongoing development. Pull requests with new features should be targeted to this branch, `develop` version is one step ahead of 'beta`

## Release process step-by-step
Assuming that all features planned to be released are implemented in `develop` branch and next release version will be `1.x.0`
1. Create [milestone](https://github.com/vcmi/vcmi/milestones) named `Release 1.x`
   - Specify this milestone for all regression bugs and major bugs related to new functionality
2. Merge `develop` branch into `beta` branch. 
   - Stabilization process will not be described here. Further it's assumed that 
3. Update [release notes](https://github.com/vcmi/vcmi/blob/beta/ChangeLog)
4. Define planned release date
5. Prepare pull request with release update for web site https://github.com/vcmi/VCMI.eu
6. Prepare pull request with updated linux build. See [example](https://github.com/vcmi/vcmi/pull/1258)
7. 