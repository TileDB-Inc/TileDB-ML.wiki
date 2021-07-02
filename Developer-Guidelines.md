# Introduction
Welcome! This page contains development guidelines specific to the `TileDB-ML` code base.

## Formatting
All changes in a PR must be formatted with `flake8` version `3.8.4` and `black` version `20.8b1`. 

If you are a frequent contributor, consider adding the following `pip install pre-commit`. The `pre-commit-config.yaml` located under `TILEDB-ML` root will run the hooks when committing. After changes are applied you should again `git add` and `git commit` the reformatted files. 

## Pull Request Annotation

We don't have a special format for PRs yet. However if you are a prospect contributor you are advised to follow the following steps for requesting changes. 

* `Title`: `[Enhancement/Feature/Fix]` followed by the PR's title
* `Description`: A short but as detailed as possible description referring to possible issues fixed, explaining the necessity of the enhancement/feature, which the proposed changes cover.
* `Changed Files`: The files affected by the PR. This will make easier lookup and faster code path check for your reviewer.

On the next iterations we will apply a more structured design for PRs.

## Branch Naming
When pushing to the repository, name your branches with a prefix that is likely unique to your name or username followed by `[feature/enhancement/fix/bug]`. For example, `kt/[feature/..]-[title-of-the-branch]`

## Pull Request Best Practices
* Pull requests should be as small as possible to accomplish a single, well-defined objective. We prefer multiple small pull requests over one large pull request. 

* We also expect Pull Requests to meet the `test coverage` standards. Mainly we prefer proper tested code that will keep the test coverage statistics to the same or higher levels. For your own convenience there is a specific `gh/action` output in `TILEDB-ML/CI` job so you can check the [tested code percentage](https://github.com/TileDB-Inc/TileDB-ML/runs/2961990090?check_suite_focus=true#step:8:41)

* Pull request should embody as few as possible external library requirements. It is a good principle to keep the project as self contained as we could.

