# Why-Ex 🚀
**Reproducible Yocto environments with Nix flakes**

---

## 🧭 Overview

Why-Ex provides reproducible development environments for the Yocto Project using **Nix**.

It eliminates host dependency issues and makes onboarding as simple as:

    nix develop

---

## 📦 Projects

### 🔧 yx-env
Core environment toolkit for Yocto:

- Nix-based dev shells
- Container images (GHCR)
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

## 🚀 Usage

### Dev shell

    nix develop .#yocto-scarthgap

### Container

    docker run -it ghcr.io/why-ex/yx-env:scarthgap

---

## 🔄 CI/CD

- GitHub Actions builds all profiles
- Containers published to GHCR
- Multi-version validation on every push

---

## 🎯 Goals

- Deterministic builds
- Cross-machine consistency
- Fast onboarding for Yocto developers
