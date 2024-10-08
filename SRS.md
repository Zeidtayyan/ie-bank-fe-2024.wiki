## GitHub Flow

The development team follows the GitHub Flow workflow for managing code changes. The process is as follows:

1. **Create a Branch**: Each new feature or bug fix is developed in its own feature branch, created from the `main` branch.
2. **Make Commits**: Developers commit changes to their feature branch as they develop the feature.
3. **Open a Pull Request**: Once the feature is complete, the developer opens a pull request to merge the feature branch into `main`.
4. **Review and Approve**: The pull request is reviewed by at least one team member, ensuring code quality and that the feature meets project requirements.
5. **Merge**: After approval, the feature is merged into `main`. Direct pushes to `main` are not allowed.

### Branch Protection Rules
To enforce this workflow, the following branch protection rules are applied to the `main` branch:
- **Require a pull request before merging**: All changes must go through a pull request.
- **Require review from at least one reviewer**: A pull request must be approved before merging.
- **Require status checks to pass before merging**: Automated tests must pass before a pull request can be merged.
- **Include administrators**: Administrators are also subject to these rules.

