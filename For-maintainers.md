This documentation is for individuals who are maintaining our kit.

## How the kit works
Our kit is built in Node.js and supports two types of projects — embeddable graphics and full-page features. To set up a project, the kit clones a template for that project, in addition to files from a shared common folder, and places them in a new repository.

### Templates

In the `templates` folder, there are three folders — `_common_/`, `feature/` and `graphic/`.

- `_common_/` — shared files between graphics and features. Includes configuration files, build and deployment scripts, utilities, shared HTML and CSS.
- `graphic/` — files specific to graphics. Includes HTML, CSS and JS scripts unique to graphics.
- `feature/` — files specific to features. Includes HTML, CSS and JS scripts unique to features.

If you edit files in the `graphic/` templates folder, your changes will be present in all future graphics. The same goes for files in the `feature/` templates folder.

If you want to add or edit a file for both features and graphics, you'll likely work in the `_common_/` folder. If there is something we include for features that we want to include for graphics, or vice versa, move it to the `_common_/` folder.

### Config

#### Locally serving

Our kit allows us to serve projects locally via `npm run serve` and hot reloading via the `serve.js` script, located in the `config/` folder.

#### Build and deployment process

We use Webpack to build our projects.

Files in the `config/scripts/` folder:
- `build.js`
- `develop.js`
- `parse.js`

Files in the `config/tasks/` folder:

### Utilities

## How to add and merge code changes

## How to open PR's

## How to review PR's

## How to release
