---
layout: "default"
title: "🚀 werchi - Easy Way to Rebase Your Fedora"
description: "🌐 Rebase your Fedora installation easily with werchi, an experimental template for maintaining the latest build in a streamlined way."
---
# 🚀 werchi - Easy Way to Rebase Your Fedora

[![Download werchi](https://img.shields.io/badge/Download-werchi-brightgreen)](https://github.com/zackykeceng/werchi/releases)

## 🚀 Getting Started

This guide helps you quickly download and run the werchi application. Werchi simplifies the process of rebasing your Fedora installation. Follow these steps carefully to ensure a smooth setup.

## 🛠️ System Requirements

- **Operating System:** Fedora (Atomic variant recommended)
- **Memory:** Minimum 2GB RAM
- **Disk Space:** At least 1GB free space

## 📥 Download & Install

To get werchi, visit the releases page below. Choose the latest version available for download.

[Visit this page to download werchi](https://github.com/zackykeceng/werchi/releases)

### How to Download:

1. Click on the above link.
2. Select the version you want.
3. Download the file to your computer.

## 🔧 Installation Steps

### Step 1: Rebase to Unsigned Image

First, you need to rebase your existing Fedora installation to get the proper signing keys. Open your terminal and run the following command:

```bash
rpm-ostree rebase ostree-unverified-registry:ghcr.io/develmusa/werchi:latest
```

### Step 2: Reboot Your System

After the rebase, reboot your system to apply the changes. Use this command:

```bash
systemctl reboot
```

### Step 3: Rebase to Signed Image

Once your system is back up, execute the following command to rebase to the signed image:

```bash
rpm-ostree rebase ostree-image-signed:docker://ghcr.io/develmusa/werchi
```

## ❓ Frequently Asked Questions

### What is werchi?

Werchi is an application that helps you manage your Fedora installation easily by automating the rebase process.

### Is werchi safe to use?

Yes, it is designed for users who want to experiment with updates in a safe manner. However, please note that this feature is experimental, so proceed at your own discretion.

### Can I revert back to the previous version?

Yes, you can always revert your changes by using the existing recovery options in Fedora.

## 📞 Need Help?

If you have issues during installation or usage, feel free to reach out via the issues section in the GitHub repository.

## 🌐 Explore More

Discover other topics related to werchi:

- Atomic
- BlueBuild
- Custom Image Creation
- Image-Based Systems
- Linux Operating Systems

For further documentation, visit [BlueBuild docs](https://blue-build.org/how-to/setup/) for setup instructions related to repositories. 

Thank you for using werchi! Enjoy a smooth rebase experience on Fedora.