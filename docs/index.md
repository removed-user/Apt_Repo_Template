---
layout: default
title: Debian Repository
---

# {{ site.github.repository_name }} Debian Repository

Official APT repository for **{{ site.github.repository_name }}**, hosted on GitHub Pages.

## Quick Installation

Run the following commands to add the GPG key and configure the APT repository:

### 1. Add the GPG signing key
```bash
curl -fsSL {{ site.url }}{{ site.baseurl }}/<KEY_NAME>.gpg | sudo gpg --dearmor -o /usr/share/keyrings/{{ site.github.repository_name }}-archive-keyring.gpg
```

### 2. Add the repository source
```bash
echo "deb [signed-by=/usr/share/keyrings/{{ site.github.repository_name }}-archive-keyring.gpg] {{ site.url }}{{ site.baseurl }} stable main" | sudo tee /etc/apt/sources.list.d/{{ site.github.repository_name }}.list
```

### 3. Update and install
```bash
sudo apt update
sudo apt install <PACKAGE_NAME>
```

> **Note:** Replace `stable` with your target distribution codename if this repository tracks specific Debian or Ubuntu releases.

## Repository Contents
* [`./dists/`](./dists/) — Release metadata and package indexes
* [`./pool/`](./pool/) — Binary `.deb` packages
* [`./<KEY_NAME>.gpg`](./<KEY_NAME>.gpg) — Public GPG key
