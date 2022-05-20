This documentation is for individuals who are maintaining our kit. [Here's the README for kit users](https://github.com/texastribune/data-visuals-create/blob/master/README.md), which focuses more on the kit's features versus its internals.

- [Slides for training on 05/20/2022 about how the kit was created](https://docs.google.com/presentation/d/1Y6fg9geISHqrePcHaeGjWW7l5amjd5i6A0pAd-_9FLY/edit#slide=id.p)
- [Recording of training on 05/20/2022](https://drive.google.com/file/d/1dRGaABiiFxsrBP2eX37zLmY-DoP45hjT/view)

## How the kit works

Our kit is built in Node.js and supports two types of projects — embeddable graphics and full-page features. To set up a project, the kit clones a template for that project, in addition to files from a shared common folder, and places them in a new repository. We work in that new repository, serving our project on our local server so we can see our changes, and then build and ship the code onto a publishable URL. Final build files are stored in the `dist/` folder.

![kit diagram](https://user-images.githubusercontent.com/16274733/165543677-549a4e89-81d5-4650-ac10-c712b0524f65.jpg)

### Templates

In the `templates` folder, there are three folders — `_common_/`, `feature/` and `graphic/`.

- `_common_/` — shared files between graphics and features. Includes configuration files, build and deployment scripts, utilities, shared HTML and CSS.
- `graphic/` — files specific to graphics. Includes HTML, CSS and JS scripts unique to graphics.
- `feature/` — files specific to features. Includes HTML, CSS and JS scripts unique to features.

If you edit files in the `graphic/` templates folder, your changes will be present in all future graphics. The same goes for files in the `feature/` templates folder.

If you want to add or edit a file for both features and graphics, you'll likely work in the `_common_/` folder. If there is something we include for features that we want to include for graphics, or vice versa, move it to the `_common_/` folder.

### Compile and build

The `config/` folder contains the scripts and configuration files needed to work on projects on a local server, as well as compile and build the project. To compile files, run `npm run build`. (This is helpful for debugging when something is showing up wrong on production, and you don't want to continuously deploy fixes to the URL.) 

All build files are stored in the `dist/` folder. The `dist/` folder also houses `manifest.json`, which lists metadata for our projects, and `rev-manifest.json`, which maps hashed style and assets filepaths to the original paths. (See description of `rev` and `rev-replace` below for an explanation on why we do this.)

Here are three of the main scripts that we execute, which are in the `config/scripts/` folder:
- `build` - runs a series of tasks to minify, postprocess and adapt our code for viewing on a browser in production 

<img width="399" alt="Screen Shot 2022-04-12 at 12 04 26 PM" src="https://user-images.githubusercontent.com/16274733/163016268-55202801-469f-4611-89ac-6320f8f67150.png">

- `develop` — runs a subset of tasks from `build.js` and loads our code onto a local server via Browsersync

<img width="488" alt="Screen Shot 2022-04-12 at 12 04 44 PM" src="https://user-images.githubusercontent.com/16274733/163016289-bbb1aba3-93bc-44e8-a270-7fe3c3fc5a95.png">

- `parse` — parses our templates for metadata

Each process relies on a chain of tasks, all of which are modularized into separate scripts in the `config/tasks/` folder. Here's a brief description of each:
- `api` - takes the value of `createAPI` from our project's config file and outputs JSON to paths, allowing us to fetch the JSON from those paths and use the data
- `clean` - removes the `dist/` and `.tmp/` folders, which house the files generated on each build. This script is typically run first, because we always want to start fresh before a build.
- `copy` - copy all of the files in the `assets/` folder (only copies images with valid extensions) to the `dist/assets/` folder so they're available to the final build files
- `graphics-meta` - scrapes graphic metadata and takes screenshots of our templates to be used in the CMS graphics plugin
- `images` - minify images in the `assets/` folder
- `last-build-time` — update the project's last build time in `project.config.js`
- `nunjucks` - creates a Nunjucks environment with custom filter functions and variables that the project uses to process Nunjucks templates. Custom Nunjucks filters take inputs and are rendered as output text.
- `rev` - reads all style and assets files, then MD5-hashes each file, truncates the hash to 10 characters, appends it to the filename and maps the modified path with the original path as a key-value pair in `rev-manifest.json`, which gets put in the `dist/` folder. We hash these files so that on each deploy, the old files are not cached and our code references the latest files.
- `rev-replace` - goes through all HTML files and replaces the paths of referenced style and assets files with the respective hashed path. `rev-manifest.json` provides the mapping.
- `scripts` - bundles JS files using `webpack`. `webpack` minifies and ["chunks"](https://webpack.js.org/guides/code-splitting/) JS code and the required libraries, in addition to taking care of the file hashing.
- `serve` - loads files onto a local server using Browsersync
- `styles` - process SaSS styles into CSS, process with `postcss` which [which takes plugins and manipulates the CSS](PostCSS can power an unlimited variety of plugins that read and manipulate your CSS), minifies CSS if we're building for production
- `templates` - takes the Nunjucks environment created in the `nunjucks` task and compiles our Nunjucks templates into HTML, minifies HTML if we're building for production
- `unused-css` - strips out any unused CSS to make our production files lighter weight

And here's a brief description of the rest of the files in the `config/` folder:
- `env` - determines whether you are in development or production mode
- `legacy-polyfills`, `modern-polyfills` - makes features available to browsers that do not support those features, used in the `webpack` configuration
- `paths` - takes the relative paths of folders and files in the application and provides the absolute paths
- `utils` - utility functions in `config/` scripts
- `webpack-utils` - utility functions for `webpack`
- `webpack.config.dev` - `webpack` configuration file for bundling while in development mode
- `webpack.config.prod` - `webpack` configuration file for bundling while in production mode

#### Local serve

1) When we run `npm run start`, our project is loaded on a local server.
2) `npm run start` calls the script `develop.js`, located in the `config/scripts/` folder. 
3) `develop.js` runs a few tasks — `clean`, `api` and `serve`. In `serve.js`, the styles and HTML are compiled, `webpack` bundles the JS using the development configuration `webpack.config.dev.js` and Browsersync runs a local server while watching our files for changes. Files are recompiled whenever changes are saved.

### Deploy

Scripts for deployment are in the top-level `utils/` folder. Once our files are compiled and build into the `dist/` folder, they are pushed to an S3 bucket and viewable on a live URL. 

When we run `npm run deploy`, `deploy.js` is run — build are uploaded to an S3 bucket, the README is updated with the project URL and the project's metadata is logged in our [data visuals work log](https://docs.google.com/spreadsheets/d/1hCP5zGx8dNxk59gI9wBSFY2juJVM8OFCDY45VnNb2nI/edit). The work log powers the CMS graphics plugin and makes our work discoverable.

### Fetch assets and data

We can fetch data from Google Docs and Sheets with ease using `npm run data:fetch`. We can also push assets up to S3 using `npm run assets:push`, and pull them back down with `npm run assets:pull`. And the same goes for `workspace/` files.

Here are the corresponding scripts, all of which are in the top-level `utils/` folder. All work with S3 buckets and rely on the `aws-sdk` package to do so:
- `pull-assets`, `push-assets` - download and upload assets files to S3
- `pull-workspace`, `push-workspace` - download and upload workspace files to S3
- `cache-lookup` - as of April 12, 2022, I (Mandi) don't know exactly what this does. I think it provides S3 with some parameters for how long certain types of content should be cached, if caching is turned on.

And in the subfolder `fetch/`, there are scripts for parsing data from Google Docs and Sheets using [ArchieML](http://archieml.org/):
- `authorize` - take care of authorization so we can connect to Google Drive
- `doc-to-archieml` - convert Google Doc text to JSON
- `sheet-by-range` - get a range of data in the first tab of a Google Sheet. The entry in `project.config.js` would look like:
```
  files: [
    {
      fileId: '17to7r_NkbAXQCOaLrIQyAgqWsAFCoF_SKlt0RnUG2VA',
      type: 'gsheet',
      options: { majorDimension: 'ROWS', range: 'A1:B2' },
      name: 'data',
    },
  ]
```
See [this documentation](https://developers.google.com/sheets/api/reference/rest/v4/spreadsheets.values/get) for more information on how to specify ranges.
- `sheet-to-data` - convert Google Sheet data to JSON
- `get-data` - run all these tasks together

### Utilities

The kit includes helper functions that are modularized into their own scripts, ready to be imported anywhere, inside `app/scripts/utils/`. Almost all of them are documented right in the respective script. Here's a rough categorization of some of them, so users and maintainers of the kit know what's available:

String helpers
- `camel-case` - converts a string from dash or underscore separated to camelCase

Number helpers
- `clamp` - takes in three parameters — a number n, minimum number and maximum number — and returns the minimum if the n is less than the minimum, returns the maximum if n is more than the maximum, returns n if n is between the minimum and maximum

D3 helpers
- `d3-base` - generates an SVG and axes for a D3 chart

Helpers for fetching data
- `get-current-url` - returns current URL
- `get-json` - light wrapper around fetch that assumes you're seeking a JSON response
- `load-json-script` - grabs the contents of a `jsonScript` created JSON inline string and returns it as a JSON object
- `make-api-request` - a helper function for requesting data from the toolkit's API deploy
- `parse-query-string` - converts a query string into an object, where each provided parameter is turned into a key/value pair
- `serialize-query-string` - converts an object of key/value pairs into an encoded query string

## How to add, test and merge code changes

1) Make sure you have the latest code by running `git pull` inside the repository `data-visuals-create`.
2) Always check out a new branch to make changes on with `git checkout -b <new-branch>`.
3) The easiest way to make and test changes is by:
a. Create a new graphic or feature with the local version of the kit. To create a project with the local version, run `path/to/data-visuals-create/bin/data-visuals-create graphic name-of-graphic`. Basically, you are just running the `data-visuals-create` executable in the `bin/` folder from wherever you are relative to the kit repository.
b. Make changes in that generated graphic or feature repository. That way, you can serve the project locally and see how the changes are impacting the project immediately, rather than playing a guessing game.
b. Once you're satisfied with the changes, migrate the changes to the local version of the kit on its separate branch.
c. Go to Step A again and generate a new graphic or feature. Did your changes work as expected? You'll go through this cycle several times before you're satisfied. Make sure you're committing your changes often.
5) Once you're done making changes, record the changes in the kit's `CHANGELOG.md` and assign a version that the changes will be released under (but don't assign a date yet, because the date should be the day that the changes are merged in). Reference previous CHANGELOG entries for the format. We use [Semver](https://semver.org/) to handle versioning. Here's questions to consider when deciding if changes warrant a major version bump:

- Does anything depend on what you're changing?
- Do these changes break already existing graphics that used the previous version?
- Does the workflow for graphics on older versions no longer work?

6) Once you've decided on a version, change the version in `package.json` and `package-lock.json`.
7) Make sure everything is committed and pushed up.

## How to open PR's

1) Open a PR comparing your branch against the `master` branch. Make sure your branch is up-to-date with master. If it's not, you'll need to run `git rebase master` on your branch, which will take the changes on `master` and put them on your branch. Then run `git push --force-with-lease` to push your updated branch up.
2) Make sure you include the list of changes (which you should've already recorded in the CHANGELOG) and instructions for how the reviewer should test your changes in the PR description. [Here's an example.](https://github.com/texastribune/data-visuals-create/pull/108) Keep in mind the backwards compatibility of your changes — once they are merged in, do they break any existing configurations users have to use the kit?
3) Request a reviewer(s).

## How to review PR's

1) Go through the list of instructions provided by the owner of the PR. Again, keep in mind backwards compatibility — what could the changes break? 
2) Change the date next to the version that the changes are listed under in the CHANGELOG. This is the date of when the changes are merged in.
3) Approve and merge the PR.

## How to release

1) [Draft a release attached to the new version in GitHub.](https://github.com/texastribune/data-visuals-create/releases) You can see how [previous releases were written](https://github.com/texastribune/data-visuals-create/releases) — it just shows the CHANGELOG entry associated with that version.
2) Run `git checkout master` in the kit repository so you're on the `master` branch. 
3) Run `git pull` to pull the new version tag.
4) Run `npm run publish` in the repository to publish the latest version to the `npm` registry, so other users can access it when they run `npx @data-visuals/create@latest`. You will be prompted for a one-time code, which is available in 1Password.
