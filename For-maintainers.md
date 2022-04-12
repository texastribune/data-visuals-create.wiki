This documentation is for individuals who are maintaining our kit.

## How the kit works
Our kit is built in Node.js and supports two types of projects — embeddable graphics and full-page features. To set up a project, the kit clones a template for that project, in addition to files from a shared common folder, and places them in a new repository. We work in that new repository, serving our project on our local server so we can see our changes, and then build and ship the code onto a publishable URL.

<insert diagram>

### Templates

In the `templates` folder, there are three folders — `_common_/`, `feature/` and `graphic/`.

- `_common_/` — shared files between graphics and features. Includes configuration files, build and deployment scripts, utilities, shared HTML and CSS.
- `graphic/` — files specific to graphics. Includes HTML, CSS and JS scripts unique to graphics.
- `feature/` — files specific to features. Includes HTML, CSS and JS scripts unique to features.

If you edit files in the `graphic/` templates folder, your changes will be present in all future graphics. The same goes for files in the `feature/` templates folder.

If you want to add or edit a file for both features and graphics, you'll likely work in the `_common_/` folder. If there is something we include for features that we want to include for graphics, or vice versa, move it to the `_common_/` folder.

### Config

The `config/` folder contains the scripts and configuration files needed to work on projects on a local server, as well as build and deploy the projects to a live URL. We also store our `webpack` configuration files in here — one for development and one for production.

Here are three of the main scripts that we execute, which are in the `config/scripts/` folder:
- `build` - runs a series of tasks to minify, postprocess and adapt our code for viewing on a browser in production 
- `develop` — runs a subset of tasks from `build.js` and loads our code onto a local server via Browsersync
- `parse` — parses our templates for metadata

Each process relies on a chain of tasks, all of which are modularized into separate scripts in the `config/tasks/` folder. Here's a brief description of each:
- `api` - takes the value of `createAPI` from our project's config file and outputs JSON to paths, allowing us to fetch this JSON and use the data
- `clean`
- `copy`
- `graphics-meta` - scrapes graphic metadata and takes screenshots of our templates to be used in the CMS graphics plugin
- `images`
- `last-build-time` — update the project's last build time in `project.config.js`
- `nunjucks` - creates a Nunjucks environment with custom filter functions and variables that the project uses to process Nunjucks templates. Custom Nunjucks filters take inputs and are rendered as output text.
- `rev-replace`
- `rev`
- `scripts`
- `serve` - loads files onto a local server using Browsersync
- `styles`
- `templates`
- `unused-css` - strips out any unused CSS to make our production files lighter weight

And here's a brief description of the rest of the files in the `config/` folder:
- `env`
- `legacy-polyfills`
- `modern-polyfills`
- `paths`
- `utils`
- `webpack-utils`
- `webpack.config.dev`
- `webpack.config.prod`

#### Locally serving

1) When we run `npm run start`, our project is loaded on a local server. `webpack` bundles our files using the development configuration `webpack.config.dev.js`, and Browsersync runs a local server while watching our files for changes.
2) `npm run start` calls the script `develop.js`, located in the `config/scripts/` folder. 
3) `develop.js` runs a few tasks — `clean`, `api` and `serve`. `serve.js` calls Browsersync.

#### Build and deployment process

We use `webpack` to build our projects.

### Utilities

## How to add and merge code changes

1) Make sure you have the latest code by running `git pull` inside the repository `data-visuals-create`.
2) Always check out a new branch to make changes on with `git checkout -b <new-branch>`.
3) The easiest way to make changes is creating a new graphic or feature with the local version of the kit, making changes there, migrating the changes to your new branch on `data-visuals-create` and going through these steps again. To create a project with the local version, run `path/to/data-visuals-create/bin/data-visuals-create graphic name-of-graphic`. Basically, you are just running the `data-visuals-create` executable in the `bin/` folder from wherever you are relative to the repository.
4) Make sure you're committing often.
5) Once you're done making changes, record the changes in the `CHANGELOG.md` and assign a version that the changes will be released under. Reference previous CHANGELOG entries for the format. We use [Semver](https://semver.org/) to handle versioning. Here's questions to consider when deciding if changes warrant a major version bump:

- Does anything depend on what you're changing?
- Do these changes break already existing graphics that used the previous version?
- Does the workflow for graphics on older versions no longer work?

## How to open PR's

1) Open a PR comparing your branch against the `master` branch. Make sure you include the list of changes (which you should've already recorded in the CHANGELOG) and instructions for how the reviewer should test your changes in the PR description. [Here's an example.](https://github.com/texastribune/data-visuals-create/pull/108) Keep in mind the backwards compatibility of your changes — once they are merged in, do they break any existing configurations users have to use the kit?
2) Request a reviewer(s).

## How to review PR's

1) Go through the list of instructions provided by the owner of the PR. Again, keep in mind backwards compatibility — what could the changes break? 
2) Change the date next to the version that the changes are listed under in the CHANGELOG.
3) Approve and merge the PR.

## How to release

1) [Draft a release attached to the new version in GitHub.](https://github.com/texastribune/data-visuals-create/releases)
2) Run `git pull` to pull the new version tag.
3) Run `npm run publish` in the repository to publish the latest version to the `npm` registry, so other users can access it. You will be prompted for a one-time code, which is available in 1Password.
