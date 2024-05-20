### Workflow files

dai-release-backend-publish.yaml - Publish dai-release-backend plugin to NPM repositories. This is a manual step

dai-release-common-publish.yaml - Publish dai-release-common plugin to NPM repositories. This is a manual step

dai-release-publish.yaml - Publish dai-release plugin to NPM repositories. This is a manual step

dai-release-backend-push.yaml - Push to main on dai-release-backend plugin. This runs when PR merged to main branch. It builds the main branch and publish to GITHUB and creates tag.

dai-release-common-push.yaml - Push to main on dai-release-common plugin. This runs when PR merged to main branch. It builds the main branch and publish to GITHUB and creates tag.

dai-release-push.yaml - Push to main on dai-release plugin. This runs when PR merged to main branch. It builds the main branch and publish to GITHUB and creates tag.

plugins-pr.yaml - This workflow will run when PR is created. It builds the PR branch.

reusable-build.yaml - Has the build steps

github-publish.yaml - Code to publish to GITHUB

npm-publish.yaml - Code to publish to NPM

update-dependency.yaml - Update the common dependency versions to frontend and backend modules.

version.yaml - Creates versions based on the PR title.

pr_template.md - Template to create PR's