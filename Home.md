### Regenerate Sizes

This script can be used from the root directory of **pixi.js** to generate the file sizes for all builds. Must be run after `npm run build:prod`.

```js
const fs = require('fs');
const path = require('path');
const batchPackages = require('@lerna/batch-packages');
const filterPackages = require('@lerna/filter-packages');
const { getPackages } = require('@lerna/project');
const chalk = require('chalk');

async function getSortedPackages() {
    const packages = await getPackages(__dirname);
    const filtered = filterPackages(packages, "@pixi/*", null, false);
    return batchPackages(filtered)
        .reduce((arr, batch) => arr.concat(batch), []);
}

(async function() {
    const packages = await getSortedPackages();
    const sizes = {};
    packages.forEach(pkg => {
        const {name, location} = pkg;
        const {bundle} = pkg.toJSON();
        const output = path.join(location, bundle.replace(/\.js$/, '.min.js'));
        if (fs.existsSync(output)) {
            console.log(chalk.red('ERROR: Run "npm run build:prod" first.'));
            process.exit();
        }
        const {size} = fs.statSync(output);
        sizes[name] = size;
    });
    console.log(JSON.stringify(sizes, null, 2));
})();
```