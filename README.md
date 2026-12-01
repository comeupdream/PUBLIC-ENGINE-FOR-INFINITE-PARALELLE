# Public engine for INFINITE ∥ PARALLEL LABS

This repository holds **workflows only**. Each one checks out the private repository
(`comeupdream/INFINITE-PARALLEL-LABS`) with the `PRIVATE_REPO_TOKEN` secret, runs that repository's own code on its
own data, and commits the results back **there**. Nothing is stored here. It exists because a public repository's
Actions minutes are free.

The workflows are generated from the private repository's by `scripts/public-engine.py`; edit those and regenerate.
Runs start by hand (or by dispatch); there are no push, schedule or pull-request triggers.

Setup, once: a fine-grained personal access token with access to `INFINITE-PARALLEL-LABS` only, permission
**Contents: Read and write**, saved here as the repository secret `PRIVATE_REPO_TOKEN`. Then run **Check the token**.
