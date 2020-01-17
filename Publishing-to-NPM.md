`data-visuals-create` is published to npm at [https://www.npmjs.com/package/@data-visuals/create](https://www.npmjs.com/package/@data-visuals/create). 

After releasing a new version of `data-visuals-create`:
1) Log in to npm on your Terminal by running `npm login`.
2) The Texas Tribune's npm credentials are in 1Pass. Search `npm` and you'll see our username and password.
3) Paste the username and password when it prompts you for each. You can use `tech@texastribune.org` for the email. 
4) Woohoo! You should be logged in. Check that you're on the most up-to-date master branch of `data-visuals-create` with the most recent tag. If you tagged and released a version using the Github UI, you can run `git pull` to make sure the remote tag is on your local branch.
5) Run `npm publish`, and watch the magic happen.
6) Check [https://www.npmjs.com/package/@data-visuals/create](https://www.npmjs.com/package/@data-visuals/create) to see your latest version up on npm.

If you get the error `You cannot publish over the previously published versions: <version-number>`, it's because you haven't bumped the version in `package.json` and `package-lock.json`. Change the version to the latest in `package.json`, run `npm install` to update `package-lock.json`, and commit the files.

If you want each version to be published to npm, follow the above steps after each version release. Otherwise, `npm publish` will just publish the latest version.