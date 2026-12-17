# Oroblanco OS

**Pure Hardware. Open Kernel.**

Oroblanco OS is an early-stage project to build an open, immutable Linux
workstation for Mini PCs and laptops. The intended foundation is
[Universal Blue](https://universal-blue.org/) and
[`bootc`](https://bootc-dev.github.io/bootc/), with a
[COSMIC](https://system76.com/cosmic/) desktop and attention to Hong Kong and
Asian workflows.

![Oroblanco OS banner](./assets/readme-banner.jpeg)

## Current status

This repository currently contains the project vision and contributor
documentation. **There is no buildable OS image, installer, published ISO, or
automated build pipeline in this repository yet.** The base image and its
compatibility with COSMIC and `bootc` still need to be selected and verified.
Do not follow third-party commands to switch or install an Oroblanco OS image
until the project publishes and verifies one.

Testing an existing Universal Blue system on a separate machine can help
contributors learn about the upstream environment, but that system is not yet
an Oroblanco OS release.

## What we aim to build

- An image-based operating system with atomic updates and rollback using `bootc`.
- A COSMIC desktop with Chinese and English input, fonts, and workflows.
- An Oroblanco App Store for discovering and installing applications.
- Reliable Mini PC and laptop support, including power and hardware testing.
- Isolated applications and development or AI workloads where appropriate.
- Reproducible builds, transparent releases, and a welcoming contributor process.

These are goals, not claims about features already implemented.

## How the project fits together

![Conceptual Oroblanco OS architecture showing image builds, bootc deployments, applications, persistent state, and hardware](./assets/system-architecture.jpeg)

This diagram illustrates the intended architecture; the components and tools
shown are examples, not a record of what has been built or decided.

The planned OS image will describe the system base and its customizations as
version-controlled build inputs. An OCI image is the packaged result; `bootc`
can deploy compatible images as operating system updates. An installer image
would be a separate output built from a verified OS image. The installed
system's persistent data must be managed separately from the image so updates
do not replace user data.

The exact base image, packages, installer configuration, and release process
have not yet been decided.

The planned App Store would provide an application installation experience
separate from OS image updates. Its application formats, sources, security
model, and implementation have not yet been decided.

See [Architecture benefits and trade-offs](./ARCHITECTURE-BENEFITS.md) for
the rationale and limitations of this approach.

## Roadmap

1. Evaluate an appropriate Universal Blue base and verify its `bootc` and
   COSMIC compatibility.
2. Add a minimal, reproducible OS image definition and document how to build
   and test it.
3. Validate boot, networking, updates, rollback, and persistent data in a
   virtual machine or on dedicated test hardware.
4. Add and verify an installer image and automated builds.
5. Develop localization, hardware support, the App Store, and other features
   incrementally.

## Contributing

Documentation, research, testing, design, and code contributions are welcome.
Start with [CONTRIBUTING.md](./CONTRIBUTING.md) for the current priorities,
how to propose work, and the pull request process. Please discuss substantial
changes before implementing them.

## License and trademarks

The project license has not yet been specified. This must be resolved before
contributors can rely on stated terms for using or redistributing project
contents.

Linux is the registered trademark of Linus Torvalds. Fedora, Universal Blue,
COSMIC, and other project names belong to their respective owners; Oroblanco OS
is an independent project.
