# DEV FLOW

1/ Get reqs for the `Feature`

2/ Clone target repo (if any)

3/ Create a branch from `Stagging`

> using github GUI

> branch name:

- NEWFEATURE\_{feature name}

- HOTFIX\_{feature name}

- ENCHANCE\_{feature name}

- REFACTOR\_{feature name}

- OTHER\_{feature name}

4/ Fetch and pull new code

5/ Coding

6/ Merge your branch to `Pre-stagging` and test

7/ Push from local to Github -> your branch -> create a pull request to `Stagging`

> request for review

DEV JOB DONE HERE

# REVIEWER FLOW

1/ check and resolve merge conflict (if any)

2/ merge `Feature` code to Pre-stagging

3/ test `dev_env`

4/ if 3/ ok, merge to Master and deloy to `product_env`

# FOR WHAT AND WHY?

we will use CI/CD for better code-to-product cycle

- `pre-stagging` will automatic deloy to `dev_env` which we can test the new `feather`

- `stagging` just a place for back up and store code, if `pre-stagging` deloy fail and mess things up, we will rebuild `pre-stagging` from `stagging`

- `master` will automatic delow to `product_env`
