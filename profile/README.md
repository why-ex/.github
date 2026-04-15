# Why-Ex 🚀  
![Build](https://img.shields.io/github/actions/workflow/status/why-ex/yx-env/nix.yml?branch=main)
![Container](https://img.shields.io/badge/registry-ghcr.io-blue)
![License](https://img.shields.io/github/license/why-ex/yx-env)

### Reproducible Yocto Development, Finally.

---

> Build Yocto the same way. Every time. On every machine.

---

## 🧭 Overview

Why-Ex provides deterministic, ready-to-use development environments for the Yocto Project using **Nix flakes**.

It also embraces modern **kas-based workflows**, delivering containerized environments aligned with specific Yocto and kas versions.

No more:
- broken host setups  
- inconsistent toolchains  
- mismatched kas versions  
- slow onboarding  

Just reproducible environments that work everywhere.

---

## ⚡ What You Get

- ❄️ Fully reproducible dev environments (Nix)
- 🐳 Prebuilt container images (GHCR)
- 🔁 Multi-version Yocto support
- 📦 kas-ready container profiles
- 🔒 Version-pinned build environments (Yocto + kas)
- ⚙️ Automated CI builds
- 🧰 Instant dev shells

---

## 🚀 Quick Start

### Dev shell

    nix develop .#yocto-kirkstone

### Container

    docker run -it ghcr.io/why-ex/yx-env:kirkstone

---

## 📦 Core Project

### 🔧 yx-env

The entry point into Why-Ex:

- Development shells via Nix
- Container images for CI and local use
- Unified toolchains across Yocto versions
- kas-compatible container environments

👉 https://github.com/why-ex/yx-env

---

## 🌿 Supported Yocto Versions

| Branch      | Type | Status |
|------------|------|--------|
| kirkstone  | LTS  | ✅ Stable |
| scarthgap  | LTS  | ✅ Stable |
| whinlatter | Dev  | 🚧 In progress |

---

## 📦 kas Integration

Why-Ex includes dedicated profiles such as:

- `yocto-kirkstone-kas52`
- `yocto-scarthgap-kas52`

These profiles provide **fully reproducible, containerized kas environments**.

### ✅ Why this matters

- 📌 **Version pinning**  
  Each profile locks:
  - Yocto release  
  - kas version  
  → ensuring *known-good builds*

- 🔁 **Reproducibility**  
  The same kas + Yocto combination works identically:
  - across developers  
  - in CI pipelines  

- 🐳 **CI-ready environments**  
  Perfect for automated builds using GitHub Actions or other CI systems

- 🧩 **Separation of concerns**  
  Why-Ex provides:
  - execution environments (containers, shells)  
  while kas defines:
  - build configuration (YAML)

---

## 🔄 CI / Automation

Every push:

- builds all supported environments  
- validates reproducibility  
- builds kas-enabled container profiles  
- publishes container images to GHCR  

Ensuring consistency across all machines and developers.

---

## 🎯 Philosophy

Why-Ex is built on:

- **Reproducibility first**  
- **Minimal friction**  
- **Explicit versioning**  
- **Automation over manual setup**  
- **Environment consistency across dev + CI**

---

## 🤝 Contributing

Contributions are welcome:

- Add new Yocto or kas profiles  
- Improve environments  
- Extend CI workflows  

---

## 📬 Get Involved

Open an issue or start a discussion to collaborate or integrate Why-Ex into your workflow.
