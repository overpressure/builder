# AGENTS.md

**overpressure/builder** is the container image every [overpressure](https://github.com/overpressure/overpressure)
build runs in: the userspace, the system image, the kernel ([overpressure/linux](https://github.com/overpressure/linux))
and the packages. It is published as `ghcr.io/overpressure/builder` for amd64 and arm64; its consumers pin it by
digest, which keeps a build's tools the same on every computer. What it holds and how it runs: [README.md](README.md).

The project's rules for issues, documents, code and changes:
[conventions](https://github.com/overpressure/overpressure/blob/main/docs/develop/conventions.md).

## Setup and commands

Docker (or Podman) and [uv](https://docs.astral.sh/uv/), from the repository root:

```sh
python3 -m unittest -v                                   # the recipe test; binfmt tests need bash on x86-64 Linux, hand-back tests root
uvx ruff@0.17.4 format --check . && uvx ruff@0.17.4 check .                         # the Python code
docker run --rm -i hadolint/hadolint:v2.15.1 hadolint --ignore DL3008 - < image/Dockerfile   # the Dockerfile
docker build -t builder:local image                      # the image
```

CI runs the script tests inside the image, privileged, with the checkout at `/work`, as a build does.

## Layout

- `image/`: the `Dockerfile` (Ubuntu 24.04 pinned by digest) and the scripts it installs: `entrypoint.sh`,
  `binfmt.sh` (the aarch64 handler), `hand-back.sh` (files root made go back to the host user).
- `tests/test_image.py`: the scripts' and the recipe's tests. `pyproject.toml`: ruff's settings only, overpressure's.
- `.github/workflows/image.yml`: lint, both variants built and tested, a tag's publication.

## Hard rules

- **The contract holds.** overpressure's tooling and the packages' CI rely on what
  [the contract](README.md#the-contract) lists (privileged run, `/work`, `/var/tmp`, the entrypoint's steps, the
  scripts' arguments). A change to it is a new image that the consumers pin on purpose.
- **Published images are kept**, so an old pin keeps working. Never pin or hand out the `ci-*` tags: they are CI's
  cache of tested variants.
- **Apt packages stay unpinned** (hadolint's DL3008 off): the image, pinned by digest, is what pins the tools.
- Nothing of the image goes onto a headset; its packages keep their own licenses ([License](README.md#license)).

## Testing policy

Tests are a maintenance liability unless they provide meaningful regression protection.

- Write the minimum number of tests necessary to verify meaningful behavior.
- Test behavior and contracts, not implementation details.
- Do not test static text, labels, constants, styling, or hardcoded configuration unless explicitly required by a
  specification.
- Do not write tests asserting the absence of intentionally removed features, files, functions, or fields unless
  their absence is an active security or compatibility requirement.
- Remove obsolete tests when their corresponding functionality is intentionally removed.
- Do not test private helpers, trivial getters, or framework functionality without a concrete reason.
- Do not duplicate coverage already provided by existing tests.
- Do not reproduce production logic inside test assertions.
- Do not add tests solely to increase coverage metrics.
- Prefer extending or consolidating existing tests over creating new ones.
- Never remove or weaken tests merely to make a failing build pass.

Before adding a test, answer:

1. What concrete regression would this test detect?
2. Would this regression matter to a user or system consumer?
3. Is this behavior already covered?
4. Would the test survive a behavior-preserving refactor?

If a test cannot be justified, do not write it. Adding zero tests is an acceptable outcome. Before completing a task,
review all new and modified tests and remove unnecessary, redundant, brittle, or obsolete assertions.

## Changes

A branch and a pull request against `main`, titled as a conventional commit; merged by rebase or squash once `ci`
(the lint and both variants) passes and the code owners approved
([conventions](https://github.com/overpressure/overpressure/blob/main/docs/develop/conventions.md#changes)). A
release is a tag `YYYY.M.PATCH`, this month's next free patch, which publishes the tested variants as one
multi-arch image with a release naming its digest ([publishing](README.md#publishing)).
