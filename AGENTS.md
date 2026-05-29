# Testing

- To run unit tests: `pushd build; ninja && ctest --parallel; popd`
- To get code coverage: `bash coverage.sh`
- Any time a new test is added, you must run cmake for cmake/ctest to recognize the new test.
- To run lint: `bash format.sh`
- It's important to run lint and unit tests after making changes to the source code.

## Rollout Policy

- IMPORTANT: NEVER introduce feature flags, toggles, or partial/staged rollouts for new functionality. Ship every requested feature in full, enabled for all users in a single change.
- IMPORTANT: New functionality MUST replace the legacy implementation it supersedes — delete the old code path, do not leave it to coexist behind a flag or branch.
