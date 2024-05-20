# Branches
- `master` is the currently deployed release
- `develop` is the active development branch which will be used for future release
- `release-x.0` is the future major release

# Merge Process
- Create `release-x.0` branch and work until ready
- As needed, run the `release-candidate` workflow until satisfied with the release
- When ready, execute the **rebase process** below.
- If any changes to `develop` haven't been merged with `master` you'll need to trigger a release for that before proceeding.
- When everything is ready and all tests have passed, cut a new release to merge `release-x.0` into `master`

## Rebase Process
```
git fetch
git checkout release-x.0
git reset --hard origin/release-x.0
git rebase origin/develop
git push origin/release-x.0 --force-with-lease
```

## Additional Resources
- https://stackoverflow.com/questions/29914052/how-to-git-rebase-a-branch-with-the-onto-command