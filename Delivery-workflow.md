![Pipelines](https://github.com/sylvaindecout/pumpkin-spice-latte/assets/32018249/ff575689-72be-430b-ab66-182c7b6be614)

1. Source code update is pushed to Git repository
2. Push triggers CI/CD pipeline
3. CI/CD pipeline fetches source code to start build
4. During build, static code analysis is published to SonarCloud
5. Built artifact is published to container registry
6. Built artifact is deployed to target environment (only applicable for main branch)

# Git repository

* Branching strategy: [Scaled trunk-based development](https://trunkbaseddevelopment.com)
* Default branch: `main`
* Merging strategy: Only allow rebase merging, no merge commits
* Commit format: [Gitmoji](https://gitmoji.dev/specification)
* Branch name format: [Simplified Git branch naming convention](https://dev.to/varbsan/a-simplified-convention-for-naming-branches-and-commits-in-git-il4)
