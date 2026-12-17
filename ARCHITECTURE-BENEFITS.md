# Why an image-based and containerized architecture?

Oroblanco OS aims to combine an image-based system managed by `bootc` with
isolated desktop applications and development environments. Flatpak, Podman,
and Distrobox are possible parts of that design. These are goals to evaluate,
not features already implemented or guarantees of the finished OS.

## 1. Fewer dependency conflicts

The OS image defines a consistent system base. Flatpak applications can use
separate runtimes, which may be shared between applications, while containers
can provide different versions of development tools. For example, projects can
use different Python versions without replacing the host's Python.

Isolation reduces conflicts; it does not eliminate application bugs,
incompatible runtimes, or the need to maintain dependencies.

## 2. A more manageable system base

An image-based, normally read-only system base discourages ad hoc changes to
system files. Tools installed inside a development container can be removed
with that container instead of being installed into the base image.

`bootc` supports staging updates and rolling back to a previous deployment,
when one is available. Applying a rollback requires a reboot. A rollback is
not a backup: it does not necessarily restore user files, application data, or
all system configuration. Containers may also leave data in volumes or mounted
host directories after removal.

## 3. More control over application access

Flatpak sandboxes and portals can restrict how applications access the host and
help users grant access to selected resources. Containers can also isolate
workloads from the host.

Actual protection depends on each application's permissions, container
configuration, and the host. Applications may be granted network, device, or
filesystem access; Distrobox environments are designed for host integration
and should not be assumed to provide strong security isolation. Review
permissions and avoid treating a sandbox as a substitute for updates, trusted
software, or backups.

## 4. Easier-to-rebuild environments

Version-controlled build inputs, such as a `Containerfile`, can describe the
system image and development environments. Sharing these definitions can make
it easier to recreate and troubleshoot a setup on another machine.

An identical result is not automatic: image tags and package sources can
change, and hardware can differ. Reproducible builds require controlled inputs
and verification. Personal files, application data, credentials, and local
configuration also need a separate backup and restore plan.

## 5. More predictable updates

`bootc` can stage an image update as a separate deployment, allowing a system
to continue running its current deployment until reboot. If an update fails,
the previous deployment can provide a recovery option where available.
Applications and development environments can be updated separately from the
base system.

This reduces some update risks, but does not guarantee recovery from hardware
failure, bootloader problems, data loss, or incompatible changes to persistent
data. Independent applications and containers still need security updates.

## Trade-offs

### Storage overhead

Different Flatpak runtimes, container images, and OS deployments can consume
additional disk space. Layers and runtimes may be shared, so the actual overhead
depends on the software installed and the deployments retained. Smaller
drives may need closer monitoring and occasional cleanup.

### Permissions and convenience

Sandboxed applications may not be able to access a folder, USB device, or
another application's tools without appropriate permissions or integration.
Portals can provide access to selected resources, while tools such as Flatseal
can help inspect and adjust Flatpak permissions. Extra access can reduce
isolation, so it should be granted only when needed.

### Desktop and development integration

Fonts, Chinese input methods, dark mode, and cursor themes may not behave
consistently across all sandboxed applications and desktop environments.
These cases need testing, particularly for CJK and Wayland workflows.

An editor installed as a Flatpak may not directly see tools on the host or in
a Distrobox. Depending on the editor and setup, integration may require
configuration, a supported remote development workflow, or running the editor
in the development environment instead.

### A different way to install software

Users need to decide which changes belong in the OS image, a desktop
application, a development container, or persistent storage. Installing a
temporary command-line tool can take more thought than using a traditional
host package manager. Some tools also need host or hardware access that a
container cannot provide without additional configuration.

### System changes and restarts

Changes to the image, such as adding some drivers, kernel modules, or core
packages, generally require building and deploying a new image and rebooting
to use the new deployment. This can slow down experimentation compared with
installing a package directly on a mutable system. The precise workflow and
restart frequency depend on the change and have not yet been established for
Oroblanco OS.

These trade-offs may not suit every user or workload. Maintaining image
builds, application sources, updates, and backups also adds operational work.

See the [README](./README.md) for the current project status and roadmap.
