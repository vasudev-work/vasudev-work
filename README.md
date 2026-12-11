<div align="center">

# Vasudev

**Building Nijatva — a suite of Android apps that work offline, show no ads, and never track you.**

[![Apps](https://img.shields.io/badge/apps-20-000000?style=flat-square&labelColor=000000&color=c2664b)](https://github.com/nijatva)
[![Repos](https://img.shields.io/badge/repositories-33-000000?style=flat-square&labelColor=000000&color=c2664b)](https://github.com/nijatva)
[![Offline](https://img.shields.io/badge/offline--first-yes-000000?style=flat-square&labelColor=000000&color=c2664b)](#principles)
[![Ads](https://img.shields.io/badge/ads-none-000000?style=flat-square&labelColor=000000&color=c2664b)](#principles)

</div>

---

## What Nijatva is

A suite of Android apps that each install alone and work alone — notes, files, photos, camera,
contacts, dialer, messages, browser, music, video, vault, launcher — built on one rule:

> **No ads. No tracking. Ever.**

No accounts. No cloud. No analytics SDK. Nothing leaves the phone unless you send it yourself.

It is not a company with a marketing budget. It is one person building the phone software he
wanted to use.

---

## What I'm building right now

| Piece | What it does | Status |
|---|---|---|
| **Launcher** | home screen, app drawer, universal search, Quick Settings shade | in progress |
| **Settings** | the suite's control panel — themes, default apps, privacy | first version pushed |
| **Hub** | local search index so one search box finds notes, files and photos | contract done, wiring next |
| **Vault** | encrypted storage that other Nijatva apps can read through a signature permission | source ready |

The goal is not "another app". It is a phone where the apps feel like one system — same
typography, same shapes, same navigation — without a single byte going to a server.

---

## The apps

| App | What it does | App | What it does |
|---|---|---|---|
| **Launcher** | home, drawer, search | **Vault** | encrypted storage |
| **Notes** | notes with search | **Photos** | local photo library |
| **Files** | file manager, ZIP, storage | **Camera** | capture, QR |
| **Browser** | offline-first browser | **Photo Editor** | crop, adjust, filters |
| **Contacts** | contacts | **Music** | local playback |
| **Dialer** | phone | **Video** | local playback |
| **Messages** | SMS | **Translate** | on-device translation |
| **AI** | on-device assistant | **Appstore** | installs from a signed index |

Each app is a separate repository, so you can read, build and install one without the rest.

---

## Principles

**Offline first.** Every app works with the network off. Three of them use the network on
demand — the browser, RSS and the store — and each one says so in its own README.

**No ads, no analytics.** Enforced, not promised: a release fails if an ad or analytics SDK is
found in the APK's dex.

**Your data stays yours.** No account, no sync, no telemetry. Diagnostics live on the device and
you send them yourself, if you want to.

**Honest scope.** Where an app cannot do something — a system setting it cannot change, a
feature that needs an account — it says so on screen instead of showing a toggle that does
nothing.

---

## How it is built

| | |
|---|---|
| **Language** | Kotlin for new apps, Java for the framework-only core modules |
| **UI** | Compose in media apps, plain Android views in the rest — no design framework forced on every app |
| **Dependencies** | deliberately few. The shared modules (`:signature`, `:contract`, `:hub`) have none |
| **Design** | one token set — 12 colour roles, three themes (AMOLED, Dark, Light), four accents, radius 16/20/24 |
| **Quality** | every app: lint in CI, a UI token check, and an APK scan for banned SDKs |

A note on the design: the accents are measured, not picked. Every accent colour clears a 4.5:1
contrast ratio on both AMOLED black and white — which is why the light-theme twin is darker
rather than the same hex.

---

## Selected repositories

| Repository | Why look at it |
|---|---|
| **[nijatva-launcher](https://github.com/nijatva/nijatva-launcher)** | a home screen with search, widgets, folders and a Quick Settings shade |
| **[nijatva-core](https://github.com/nijatva/nijatva-core)** | the shared modules: UI kit, IPC contract, hub provider |
| **[nijatva-browser](https://github.com/nijatva/nijatva-browser)** | an offline-first browser in Kotlin |
| **[nijatva-photos](https://github.com/nijatva/nijatva-photos)** | on-device photo library with local labelling |
| **[nijatva-vault](https://github.com/nijatva/nijatva-vault)** | AES-256-GCM vault, Keystore master key, no INTERNET permission |
| **[nijatva-settings](https://github.com/nijatva/nijatva-settings)** | the suite's control panel, written in Kotlin with no dependencies |

---

## The website

**[nijatva.github.io](https://nijatva.github.io)** — every app, what it does, and what it will
never do.

---

<details>
<summary><b>How to read this work</b></summary>

<br>

Most of these repositories are one person's attempt to answer a simple question: how much of a
phone can you rebuild without handing your data to someone else?

That means some things are polished and some are not. If you are looking for a place to help:

- **Good first issues** are labelled on each repository.
- **Design** — the token set and icon work live in `nijatva-design`.
- **Testing** — the QA tooling (`nijatva-qa`) scans APKs for banned SDKs; more checks are always welcome.
- **Translations** — Indian languages first, not as an afterthought.

If you find a privacy claim that is not true, that is a bug worth filing.

</details>

---

<div align="center">

**Made in India · No ads · No tracking · Offline-first**

</div>
