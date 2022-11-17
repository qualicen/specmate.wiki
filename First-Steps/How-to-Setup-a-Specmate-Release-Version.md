## Release

- To create a new release use the [dist tool](https://github.com/qualicen/specmate/tree/develop/dist) in the repository
- Run `./deploy.sh` with the following options
  - b: Build specmate
  - r: Create and push tag <VERSION> to git
  - z: Create an example distributable with requirements and config
- Example: `./deploy.sh brz v0.5.0` to set the specmate version to 0.5.0, build specmate, create a tag in git and create a distributable package
- The created jar files will be in the directory `dist/jars`, a package with example requirements and example config will be in directory `deploy` (when -z version is used)
- To make a release from the created tag, use the [GitHub Releases UI](https://github.com/qualicen/specmate/releases)