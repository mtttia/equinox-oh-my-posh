# 🌗 Equinox — A Minimal Oh My Posh Theme for Developers

**Equinox** is a clean, minimal, and developer-focused [Oh My Posh](https://ohmyposh.dev) theme designed for clarity and balance.  
It provides just the right amount of information — nothing more — while staying visually elegant in both **dark** and **light** environments.

---

## ✨ Overview

Equinox follows the principle of _“less is better.”_  
It displays only what matters for a productive shell session:

- 🧑‍💻 **User**
- 📂 **Path** (full or `~` relative)
- 🌱 **Git** branch & status
- 🐍 **Environment info** (Python, Node, Go, .NET, Java, Dart, K8s)
- 💲 **Command line prompt** on a clean second line

---

## 🌑 Theme Files

| File | Mode | Description |
|------|------|--------------|
| `equinox.omp.json` | 🌑 Dark | Default theme optimized for dark terminals |
| `equinox-light.omp.json` | 🌤 Light | Adapted for light backgrounds with softer tones |

---

## ⚙️ Installation

1. **Copy the theme files**
   ```bash
   git clone https://github.com/mtttia/equinox-oh-my-posh.git
    ````

2. **Use the dark theme by default**
   Add this to your `.zshrc` or `.bashrc`:

   ```bash
   eval "$(oh-my-posh init zsh --config /path/to/cloned/repo/equinox.omp.json)"
   ```

---

## 🧩 Supported Languages

Equinox currently includes runtime or environment segments for:

* **Python 🐍**
* **Node.js ⬢**
* **Go 🧰**
* **.NET ⚙️**
* **Java ☕**
* **Dart 📱**
* **Kubernetes 🧭**

> 💡 Only a few languages are implemented by default.
> If you’d like to see support for your favorite language or framework, feel free to:
>
> * Fork the repository
> * Add a new segment for your language
> * Open a **Pull Request (PR)** 🎉

Contributions that maintain the **minimal and clean aesthetic** of Equinox are warmly welcomed.

---

## 🎨 Design Philosophy

Equinox is built around:

* **Balance** — consistent visual rhythm in both modes
* **Focus** — only essential context is shown
* **Clarity** — color-coded languages and environments
* **Speed** — lightweight, no slow segments or background blocks

---

## 🧠 Recommended Setup

* **Font:** Use a Nerd Font ([JetBrainsMono Nerd Font](https://www.nerdfonts.com/font-downloads))

---

## 🪶 License

This theme is released under the **MIT License**.
Feel free to modify, share, and adapt it for your workflow.

---

> *Equinox — minimal, balanced, and powerful. Made for developers who prefer calm over clutter.*
