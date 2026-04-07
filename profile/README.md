# Why-Ex 🚀  
**Reproducible Yocto development environments powered by Nix**

---

## 🧭 What is Why-Ex?

Why-Ex provides deterministic, ready-to-use development environments for the Yocto Project using **Nix flakes**.

The goal is simple:

> Make Yocto development reproducible, portable, and fast to onboard.

---

## ⚡ Key Features

- ❄️ Fully reproducible environments (Nix-based)
- 🐳 Container images for CI and local use
- 🔁 Support for multiple Yocto LTS branches
- 🧪 GitHub Actions automation
- 🧰 Dev shells for instant setup

---

## 📦 Core Projects

### 🔧 `yx-env`
Development environments and container images for Yocto workflows.

- Dev shell (`nix develop`)
- Container builds
- Toolchain consistency across machines

### 🌿 Yocto Profiles
Profiles for different Yocto releases:

- kirkstone (LTS)
- scarthgap (LTS)
- whinlatter (latest)

Each profile defines:
- toolchain versions
- dependencies
- environment setup

---

## 🚀 Quick Start

### 1. Enter development shell

```bash
nix develop .#yocto-kirkstone
```

### 2. Or run via container

```bash
docker run -it ghcr.io/why-ex/yxenv:latest
```

---

## 🔄 CI / Automation

We use GitHub Actions to:

- build environments for all profiles
- validate reproducibility
- publish container images

Each push ensures environments stay consistent across versions.

---

## 🎯 Philosophy

Why-Ex is built around a few core principles:

- **Reproducibility first** – no “works on my machine”
- **Minimal friction** – fast onboarding for developers
- **Version clarity** – explicit support for Yocto branches
- **Automation-driven** – CI builds everything

---

## 📊 Supported Matrix

| Yocto Branch | Status | Environment |
|-------------|--------|------------|
| kirkstone   | ✅ LTS | Stable     |
| scarthgap   | ✅ LTS | Stable     |
| whinlatter  | 🚧     | Experimental |

---

## 🤝 Contributing

Contributions are welcome!

- Improve environments
- Add new Yocto profiles
- Enhance CI workflows

---

## 📬 Contact

Open an issue or start a discussion if you want to collaborate or use Why-Ex in your workflow.
