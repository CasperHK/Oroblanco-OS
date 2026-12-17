# Oroblanco OS

**Pure Hardware. Open Kernel.**  
*An inclusive, immutable, AI-ready Linux workstation OS with a Rust-powered COSMIC UI—tailored for Asian workflows, validated in Hong Kong, and built for Mini PCs, high-performance laptops, and enterprise or public-sector open-source adoption.*

![README Banner](./assets/readme-banner.jpeg)

Oroblanco OS is an immutable, atomic-update operating system engineered for compact Mini PCs and high-performance **Oroblanco Laptops**. Built on [Universal Blue](https://universal-blue.org/) and [`bootc`](https://github.com/containers/bootc) with a **COSMIC** Wayland-native desktop experience written in memory-safe Rust, it pairs a read-only, cloud-native system base with Asian localization, AI integration readiness, and enterprise-grade reliability—making open-source migration practical for everyday users, businesses, and government environments.

---

## ✨ Key Features

- **Memory-Safe COSMIC Wayland UI:** Built around the Rust-based **COSMIC** desktop stack (`libcosmic` / `iced` / Wayland compositor), emphasizing memory safety, responsive native rendering, customizable themes and layouts, and a clean foundation for bespoke workstation UI and applets.
- **Immutable Architecture & Atomic Rollbacks:** The core operating system is mounted read-only as a standard OCI container image and updated via `bootc upgrade`. If an update causes issues, rebooting into the previous deployment restores a known-good state without dependency hell or broken upgrades.
- **Mini PCs to High-Performance Oroblanco Laptops:** Designed to scale from desktop/edge Mini PCs to high-performance **Oroblanco Laptops**, with attention to thermal profiles, power management, suspend/resume reliability, display scaling, and consistent workstation workflows on both plugged-in and mobile use.
- **AI Integration Ready:** Built with containerized and modular AI readiness in mind—supporting local/edge AI workloads, private or internal model/gateway endpoints, and isolated developer/agent environments without polluting the read-only host OS or exposing sensitive workflows unnecessarily.
- **Asian & Hong Kong Workflow Ready:** Crafted around Asian and bilingual (Traditional Chinese / Simplified Chinese / English) usage habits—prioritizing CJK typography, input method readiness, everyday office/printing workflows, and real-world Hong Kong environmental and network testing.
- **Vanguard for Enterprise & Government Adoption:** Built to lower the barrier to open-source transition for enterprises and public institutions through declarative builds (`Containerfile`), reproducible system states, verifiable updates, and predictable rollbacks.
- **Hardware-Tuned Out of the Box:** Includes hardware diagnostics and monitoring utilities (`lm_sensors`, `nvme-cli`, `btop`, `fastfetch`) alongside platform-specific thermal and power configurations.
- **Modern Sandboxed & Containerized Stack:**
  - **Desktop Applications:** **Flatpak** (Flathub) isolates GUI applications from the immutable host base.
  - **Development, AI & Workloads:** **Podman** and **Distrobox** enable isolated environments and workloads without altering system files.
- **Automated Master ISO & OCI Pipeline:** GitHub Actions builds both the OCI image on GHCR and a bootable `install.iso` via `bootc-image-builder`.

---

## 📁 Repository Structure

```text
oroblanco-os/
├── .github/
│   └── workflows/
│       └── build-iso.yml      # CI/CD pipeline for OCI image & Master ISO builds
├── build_files/               # Custom systemd units, COSMIC themes/configs, thermal/power rules, and scripts
├── Containerfile              # Declarative OS image definition
└── iso-config.toml            # Installer defaults for bootc-image-builder

```

---

## 🚀 Getting Started

### Option 1: Install from the Deployable Master ISO

1. Open the **Actions** (or **Releases**) tab in this repository and download the `oroblanco-os-iso` artifact (`install.iso`).
2. Write the ISO to a USB drive using [Rufus](https://rufus.ie/), [Balena Etcher](https://etcher.balena.io/), or `dd`.
3. Boot your target Mini PC or Oroblanco Laptop from the USB drive and follow the installation prompts.

### Option 2: Switch an Existing `bootc` / Silverblue System

If you are already running a compatible Fedora Silverblue or `bootc` system, switch directly to Oroblanco OS:

```bash
sudo bootc switch ghcr.io/<your-github-username>/oroblanco-os:latest
sudo systemctl reboot

```

---

## 🔄 Updating & Rollbacks

Manage system versions cleanly as container images:

```bash
# Stage the latest OS image update
sudo bootc upgrade

# Reboot to apply the new deployment
sudo systemctl reboot

```

To revert to the previous version at any time:

```bash
sudo bootc rollback
sudo systemctl reboot

```

---

## 🛠️ Building Locally

Build the OCI image and generate a local bootable ISO using Docker/Podman with privileged mode:

```bash
# 1. Build the OCI image locally
docker build -t oroblanco-os:local -f Containerfile .

# 2. Generate the bootable ISO via bootc-image-builder
mkdir -p output
sudo docker run --rm -it --privileged --pull=newer \
  --security-opt label=type:unconfined_t \
  -v $(pwd)/iso-config.toml:/config.toml:ro \
  -v $(pwd)/output:/output \
  -v /var/lib/containers/storage:/var/lib/containers/storage \
  quay.io/centos-bootc/bootc-image-builder:latest \
  --type iso \
  --local \
  oroblanco-os:local

```

The resulting ISO will be output to `output/bootiso/install.iso`.

---

## 🗺️ Roadmap

* [x] Initial `Containerfile` based on Universal Blue Silverblue
* [x] Automated GitHub Actions workflow for GHCR image & ISO generation
* [ ] Rust-based COSMIC desktop UI customization, CJK typography/layout tuning, and custom applets
* [ ] Hong Kong user testbed & Asian localization tuning (input methods, office/printing workflows)
* [ ] AI Integration Ready baseline (containerized runtime readiness, local/private model & workflow support)
* [ ] `cosign` image signing & auditability documentation for enterprise/government pilots
* [ ] Hardware profiles for Oroblanco Mini PC lines and high-performance Oroblanco Laptop prototypes

---

## 📜 Trademark & License Notice

* Built upon open-source upstream projects including Fedora, Universal Blue, `bootc`, and COSMIC.
* *Linux® is the registered trademark of Linus Torvalds in the U.S. and other countries.* Oroblanco OS is an independent operating system project.
* Licensed under the [MIT License](https://www.google.com/search?q=LICENSE) (or your chosen open-source license).
