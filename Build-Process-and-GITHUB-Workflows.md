### Build process

* Create a new branch with Agility TIKET_ID from main branch
* Work on the story until its ready
* Create PR as in [PR Template](https://github.com/digital-ai/backstage-release/wiki/PR-Template)
* Follow the PR title Standards
* Check the Author Checklist
* Validate if PR builds are in green
* Request for Review
* Once approved, Merge to main branch
* Validate if new version of package in GITHUB registry is created and tags are created
* Validate the main branch build status to be in green
* Assign to Testing

### When PR is created

All three modules[dai-release-common, dai-release, dai-release-backend] will be built

dai-release-common will be build and linked as a dependency package for dai-release and dai-release-backend

### When PR Merged to main branch

Since merging to main branch publishes to GITHUB registry follow the PR title standard as mentioned in [PR Template](https://github.com/digital-ai/backstage-release/wiki/PR-Template) in wiki

```
PR title should follows correct format.
  - MAJOR Release is used when there are breaking changes involved
  - MINOR Release is used when enhancements are introduced
  - PATCH Release is used for defects, security, tech chores, etc.
  - pre-alpha Release is used for temporary versions.
  - Note:
    - Based on the commit messages, increment the version from the latest release.
    - Push the bumped npm version in package.json back into the repo.
    - Push a tag for the new version back into the repo.
    - [For more details on versioning](https://github.com/phips28/gh-action-bump-version/blob/master/README.md) 
```

It will look for changes in dai-release-common, dai-release and dai-release-backend

Based on changes on the particular directory, build process will start

**If there is a change in dai-release-common,**
- common will be built
- version will updated
- tag and release will be created
- published to github registry
- update dependencies in backend and frontend modules

**If there is a change in dai-release-backend**
- backend will be built
- version will updated
- tag and release will be created
- published to github registry

**If there is a change in dai-release**
- frontend will be built
- version will updated
- tag and release will be created
- published to github registry

### Publishing to NPM Repository

* The workflows *-publish.yaml should be executed for their respective modules.
* Select the branch to publish
* Select the NPM/GITHUB publish checkbox to publish in its respective registry
* Click Run Workflow to run

![image](https://github.com/digital-ai/backstage-release/assets/88083340/1bce873e-f278-465d-b1ee-cf5fcb1c5672)


### Workflow files

dai-release-backend-publish.yaml - Publish dai-release-backend plugin to GITHUB/NPM repositories. This is a manual step

dai-release-common-publish.yaml - Publish dai-release-common plugin to GITHUB/NPM repositories. This is a manual step

dai-release-publish.yaml - Publish dai-release plugin to GITHUB/NPM repositories. This is a manual step

dai-release-backend-push.yaml - Push to main on dai-release-backend plugin. This runs when PR merged to main branch. It builds the main branch and publish to GITHUB and creates tag.

dai-release-common-push.yaml - Push to main on dai-release-common plugin. This runs when PR merged to main branch. It builds the main branch and publish to GITHUB and creates tag.

dai-release-push.yaml - Push to main on dai-release plugin. This runs when PR merged to main branch. It builds the main branch and publish to GITHUB and creates tag.

plugins-pr.yaml - This workflow will run when PR is created. It builds the PR branch.

reusable-build.yaml - Has the build steps

github-publish.yaml - Publish packages to GITHUB registry

npm-publish.yaml - Publish packages to NPM registry

update-dependency.yaml - Update the dai-release-common dependency versions to frontend and backend modules.

version.yaml - Creates versions based on the PR title. We will create a tag and release for the created version.

pr_template.md - Template to create PR's