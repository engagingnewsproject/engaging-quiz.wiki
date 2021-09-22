Check node version:

    node --version

Should be: `v8.11.1`

Check npm version:

    npm --version

Should be: `5.6.0`

Check npx version:

    npx --version

Should be: `9.7.1`

If versions not installed correctly check [here](https://nodejs.org/en/).

Install the gulp command line utility:

    npm install --global gulp-cli

In the plugin root directory `/plugins/engaging-quiz-master/` create a package.json file:

    npm init

Need gulp local version @3.9.1:

    npm install --save-dev gulp@3.9.1

Run `gulp --version` to check. Should be:

    CLI version: 2.3.0
    Local version: 3.9.1

Start your dev site:

    gulp

_Pretty much the same as Gulp's quick setup [instructions](https://gulpjs.com/docs/en/getting-started/quick-start). But Gulp v3.9.1 is needed._