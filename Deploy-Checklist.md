This page documents considerations and steps to take when deploying to staging and production.

## Deploys to Staging

Deploys to the staging site are automatically initiated by merges/commits to the `dev` branch. These merges will typically come from a "feature" branch.

### Process to merge into `dev`

- Open a Pull Request from the feature branch
- Get the Pull Request approved by a relevant engineer
- Add any new environment variables to the staging environment
- Merge

### Post-merge testing

After merge, testing should be done to verify correct styles and/or backend features. This is largely dependent on the content of the changes merged in.

## Deploys to Production

Deploys to the production site are automatically initiated by merges to the `master` branch. Merges into `master` should only come from `dev` or a "hotfix" branch when necessary.

### Process to merge into `master`

- Verify testing on the staging site
- Open Pull Request from `dev` into `master`
- Add any new environment variables to the production environment
- Merge

**Some things to be mindful of:**
- **Style updates?** Bump the version number. This ultimately will force the browser to download the most updated compiled styles, as opposed to using what it may already have in its cache. You can quickly bump the version number with `npm version patch` or `npm version minor`.
  - **Note:** We can eliminate this manual step by solving [#113](https://github.com/shinetext/aurora/issues/113)
- *Other gotchas?*

### Post-merge testing

- Test the main site www.shinetext.com
  - Verify correct styling
  - Verify any backend features that may have been worked on
  - Check on Chrome and Safari on both desktop and mobile. Maybe also IE and Edge? Firefox?