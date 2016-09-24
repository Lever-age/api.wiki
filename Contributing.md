This repository will serve as the authoritative source of production code for the leverage API. This repository should never receive direct pushes from contributors. Contributing changes should instead adhere to the following workflow:

1. Fork the api repo to personal GitHub account
2. Push changes to personal fork
3. Open pull request from personal fork to **develop** branch of Lever-age/api
4. Allow another member of the project to review and merge pull request

Once the "develop" branch is deemed to be feature complete and stable, it should be merged into the master branch and tagged as a release

## Pull Request Opening and Review

Pull requests must be opened with the [provided checklist](https://github.com/Lever-age/api/blob/master/.github/PULL_REQUEST_TEMPLATE.md). The opener of the pull request is responsible for ensuring that the items in the "Development Checklist" have been verified. The reviewer of the request is responsible for ensuring that the remaining items on the checklist have been verified.

## Documentation

As specified in the pull request template, all methods should be documented. Method documentation should be written inline using [JSDoc](http://usejsdoc.org/) syntax