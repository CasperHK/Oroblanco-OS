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

- Multiple images and runtimes can use additional storage, though layers and
  runtimes may be shared.
- Users and contributors need to learn which changes belong in the system
  image, an application sandbox, a container, or persistent storage.
- Sandboxed applications may need explicit permissions or additional
  integration for files, devices, and desktop features.
- Maintaining image builds, application sources, updates, and backups adds
  operational work.

See the [README](./README.md) for the current project status and roadmap.
