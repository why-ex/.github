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

No more:
- broken host setups  
- inconsistent toolchains  
- slow onboarding  

Just reproducible environments that work everywhere.

---

## ⚡ What You Get

- ❄️ Fully reproducible dev environments (Nix)
- 🐳 Prebuilt container images (GHCR)
- 🔁 Multi-version Yocto support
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

👉 https://github.com/why-ex/yx-env

---

## 🌿 Supported Yocto Versions

| Branch      | Type | Status |
|------------|------|--------|
| kirkstone  | LTS  | ✅ Stable |
| scarthgap  | LTS  | ✅ Stable |
| whinlatter | Dev  | 🚧 In progress |

---

## 🔄 CI / Automation

Every push:

- builds all supported environments  
- validates reproducibility  
- publishes container images to GHCR  

Ensuring consistency across all machines and developers.

---

## 🎯 Philosophy

Why-Ex is built on:

- **Reproducibility first**  
- **Minimal friction**  
- **Explicit versioning**  
- **Automation over manual setup**  

---

## 🤝 Contributing

Contributions are welcome:

- Add new Yocto profiles  
- Improve environments  
- Extend CI workflows  

---

## 📬 Get Involved

Open an issue or start a discussion to collaborate or integrate Why-Ex into your workflow.
