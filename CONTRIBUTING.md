# Contributing to Oroblanco OS

Thank you for helping build Oroblanco OS. The project is at the planning stage:
there is currently no image definition, installer, release, or build pipeline.
See the [README](./README.md) for the vision and current roadmap.

## Find work or propose an idea

You can help without writing code. Useful early contributions include:

- Researching a Universal Blue base and documenting evidence for its `bootc`
  and COSMIC compatibility.
- Testing an existing upstream system on a virtual machine or dedicated Mini PC.
- Improving documentation, translations, or accessibility.
- Proposing how to verify builds, installation, updates, and rollback.
- Researching application formats and sources for the planned App Store.

Check the repository's [issues](https://github.com/CasperHK/Oroblanco-OS/issues)
and [pull requests](https://github.com/CasperHK/Oroblanco-OS/pulls) for related
work. If nothing covers your idea, open an issue describing the problem, your
proposed approach, and any relevant upstream documentation. For a substantial
change or an opinionated default, discuss it there before implementation.
For a small documentation correction, a pull request is welcome directly.

The project license is not yet specified. Please raise licensing questions
before making substantial contributions that depend on agreed terms.

## Prepare a contribution

1. Fork the repository on GitHub and clone your fork:

   ```bash
   git clone https://github.com/<your-github-username>/Oroblanco-OS.git
   cd Oroblanco-OS
   ```

2. Create a branch for your change:

   ```bash
   git switch -c describe-your-change
   ```

3. Make a focused change. Explain important design choices and update directly
   related documentation. Keep proposed system configuration declarative and
   distinguish verified behavior from plans.
4. Review your changes with `git diff --check` and `git diff`. Run any
   documented checks that apply to your change; report what you could not test.
   There are no repository build or test commands to run yet.
5. Commit and push your branch to your fork, then open a pull request against
   this repository. Link the related issue when there is one.

In the pull request, describe the problem, what changed, and how you checked it.
Include relevant output or screenshots, but remove passwords, tokens, personal
information, and other sensitive data. Be ready to discuss feedback and update
the branch.

## Hardware and system testing

Use a virtual machine or dedicated test machine where possible. Installing an
OS or writing an installer to a drive can erase data: back up anything you need
and verify the target drive before proceeding. Never assume an upstream image
is an Oroblanco OS release.

When reporting a test, include the upstream image and version, hardware model,
the steps performed, expected and actual results, and relevant sanitized logs.
Identify untested steps and whether the result was observed in a VM or on
physical hardware. Do not publish serial numbers, credentials, or private data.

## Project direction

The planned system uses an image-based, immutable base. Prefer versioned build
inputs over undocumented changes to an installed host, and consider how system
updates and rollback interact with persistent user data. Flatpak and containers
are possible ways to isolate applications and workloads; specific defaults
remain open for discussion.

As the image definition, installer, and CI are added, their owners should
document prerequisites, exact commands, expected results, and recovery steps
alongside the changes. Do not present an untested procedure as a working one.
