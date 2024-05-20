### Build process


### Pushed to main

When a PR is merged to main branch

It will look for changes in common, frontend and backend

Based on changes on the particular directory, build process will start

If there is a change in common,
- common will be built
- version will updated
- tag and release will be created
- published to github registry
- update dependencies in backend and frontend modules

If there is a change in backend
- backend will be built
- version will updated
- tag and release will be created
- published to github registry

If there is a change in frontend
- frontend will be built
- version will updated
- tag and release will be created
- published to github registry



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