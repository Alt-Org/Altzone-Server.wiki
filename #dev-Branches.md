The development process should follow these rules:

1. The dev branch is the first branch, where all PRs should go. Anybody can make a PR to this branch. All PRs and merges from this branch are going to be done to the main branch only.
2. The main branch should contain stable code only. Any small changes should happen in the dev branch. Only repository admins can make PRs and merges to this branch. All PRs and merges from this branch are going to be done to the prod branch only.
3. The prod branch should contain only stable and well-tested code since code from this branch is going to be deployed to the real server. No PRs or merges are allowed from this branch.
4. All repository collaborators are responsible for the stability of the dev branch and should check that their own changes are not breaking the existing code, at least in their own branches from which PRs to the dev branch are coming.
5. The repository admin is responsible for reviewing all PRs coming to the dev branch. The admin is also responsible for syncing the dev, main, and prod branches and verifying their stability.