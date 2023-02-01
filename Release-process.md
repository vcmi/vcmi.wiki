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
3. Bump vcmi version on `develop` branch
4. Bump version for linux on `develop` branch
### Further it's assumed that stabilisation is completed. Stabilization process is omitted in this check list.
5. Update [release notes](https://github.com/vcmi/vcmi/blob/beta/ChangeLog)
6. Create draft release page with release notes, specify `1.x.0` as tag for `master` after publishing
7. Define planned release date
8. Prepare pull request with release update for web site https://github.com/vcmi/VCMI.eu
9. Prepare pull request with updated linux build with release date. See [example](https://github.com/vcmi/vcmi/pull/1258)
10. Prepare pull request for [vcmi-updates](https://github.com/vcmi/vcmi-updates)
11. Prepare pull request for [vcmi mods repository](https://github.com/vcmi/vcmi-mods-repository)
    - There should be moving mods from `beta.json` into `github.json`
### Next items shall be done at release date
13. Check that all items from milestone `Release 1.x` completed
12. Merge pull request from item 7
13. Merge `beta` into `master`
14. Attach build artifacts for all platforms to release page
    - Android build should be prepared manually from custom branch (master)
15. Publish release page
16. Merge pull requests from 6, 8, 9
17. Write announcements in social networks