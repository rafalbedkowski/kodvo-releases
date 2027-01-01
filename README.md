# Kodvo

**English** · [Polski](README.pl.md)

A development environment in which people hand tasks to AI agents and decide on
every change. Editor, debugger, Git, databases, tests and AI in one window.

[Website](https://kodvo.io/en/) ·
[Illustrated guide](https://kodvo.io/en/guide.html) ·
[Download](https://github.com/rafalbedkowski/kodvo-releases/releases/latest) ·
[What's new](https://github.com/rafalbedkowski/kodvo-releases/releases)

![The debugger of Kodvo stopped in a JavaScript file, with the values beside the code](images/debugger.webp)

## What it does

- **A model for each kind of work.** Plans, edits, reviews and commit messages
  each have their own list of models. When one does not answer, Kodvo asks the
  next.
- **Your models and keys.** Anthropic, OpenAI, Google Gemini, Ollama, LM Studio
  or a model file on your computer. Requests go straight to the provider.
- **Terms before the start.** You see the files, the model, the commands, the
  network and the cost limit before an agent begins.
- **Every change waits for you.** Accept or reject it by file or by place.
- **A record of what was sent** to models outside your computer.
- **Works without AI too:** debugger, Git, tests, databases, API client,
  containers and Jupyter notebooks.

![The window that shows what AI gets and what it may do before a task starts](images/hand-over.webp)

## Download

| System | Newest release |
| --- | --- |
| Linux, 64-bit Intel or AMD (x86_64), glibc 2.35 or newer, such as Ubuntu 22.04 | [0.2.3](https://github.com/rafalbedkowski/kodvo-releases/releases/latest) |
| macOS, Apple silicon | [0.2.4](https://github.com/rafalbedkowski/kodvo-releases/releases/latest) |
| Windows, x64 | Not released yet |

### Install on a Mac

Download `kodvo-setup-…-macos-aarch64.zip`, open it, then open
**Install Kodvo** and choose languages and tools. The application is signed and
checked by Apple.

To have only the program, download `kodvo-…-macos-aarch64.zip`, open it and move
**Kodvo** to **Applications**.

### Install on Linux

**With the setup**, which lets you choose languages and tools: download
`kodvo-setup-…-linux-x86_64.tar.gz`, then run in the folder you saved it in

```sh
tar -xzf kodvo-setup-*-linux-x86_64.tar.gz
./kodvo-setup-*/kodvo-setup
```

**On Debian or Ubuntu**, as a package: download `kodvo_…_amd64.deb`, then

```sh
sudo apt install ./kodvo_*_amd64.deb
```

**If no window opens**, a library of the window system may be missing. On Debian
or Ubuntu this installs them:

```sh
sudo apt install libwayland-client0 libx11-6 libx11-xcb1 libxcursor1 libxi6 libxkbcommon0 libxkbcommon-x11-0 libvulkan1
```

### Check a download

Every release has a file with the SHA-256 of its packages. Save it beside your
download and run

```sh
sha256sum --check --ignore-missing SHA256SUMS-linux-x86_64
```

On a Mac:

```sh
shasum -a 256 --check --ignore-missing SHA256SUMS-macos-aarch64
```

## Report a problem

In the program choose **Help → Report a problem…**. You see everything before it
is sent and can leave out any part. If Kodvo does not start, open an
[issue](https://github.com/rafalbedkowski/kodvo-releases/issues) here. Issues are
public: do not put passwords, keys or private code in them.

## Licence

Individuals use Kodvo free of charge, also for paid work. Organizations use test
releases, those before 1.0, free of charge and need a paid licence from 1.0.
The full text applies: [English](LICENCE.md), [Polish](LICENCE.pl.md).

These are test releases. Keep your projects in Git. This repository holds the
installers; the source code of Kodvo is not public.
