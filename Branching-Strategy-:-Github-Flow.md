# About Github Flow

1. Code in master is deployable at all times.
2. When you want to start working on a new task, create a new branch off of master and give it a descriptive name.
3. Commit to that branch locally and regularly send your work to the same-named branch on the server.
4. Open a pull request when you feel your changes are ready to be merged (or even if you aren’t so sure, but would like some feedback).
5. After the new feature is revised and approved, you can merge it into master.
6. Once your changes are merged and pushed to the master, you can and should deploy immediately.

As we won't deploy until late in the project, the bullet point 6 should be disregarded and the bullet point 1 should be regarded as:

1. Code in master is ~~deployable~~ stable at all times.

### References
https://rollout.io/blog/branching-strategy/