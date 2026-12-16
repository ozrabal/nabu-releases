# Nabu

Nabu is an offline desktop app for macOS that turns your templates into finished documents:
invoices, contracts, letters, anything you write again and again. Fill in the variables, and
Nabu numbers each document, keeps it in an encrypted vault on your Mac and exports it to PDF.
It sends nothing over the network unless you ask it to check for updates.

This repository is where Nabu is released. The source code is not public.

## Download

Download `Nabu_<version>_macos-universal.dmg` from the
[latest release](https://github.com/ozrabal/nabu-releases/releases/latest). It runs on macOS 12
Monterey and later, on Apple Silicon and Intel Macs. Releases marked **Pre-release** are
release candidates for testing.

## Opening Nabu the first time

Nabu is not yet signed by Apple, so the first time you open it your Mac asks you to confirm
that you trust it. You do this once; after that Nabu opens like any other app.

<!-- From docs/release/opening-an-unsigned-build.md in the source repo, which
     release-publish.test.mjs keeps it equal to. Edit that file, then copy it here. -->

### Install

1. Open the downloaded `Nabu_<version>_macos-universal.dmg`.
2. Drag **Nabu** onto **Applications**.
3. Eject the disk image.

### Open it the first time

Open **Nabu** from Applications. macOS refuses, with a message that it cannot verify Nabu's
developer, or that Apple could not verify Nabu is free of malware. Close the message with **Done**
(macOS 15) or **Cancel** (earlier versions), not **Move to Trash**. Then, **within the
hour**, while macOS still offers the button below:

#### macOS 15 Sequoia and later

1. Open **System Settings** → **Privacy & Security**.
2. Scroll down to **Security**. Next to the message about Nabu, click **Open Anyway**.
3. A message asks again: click **Open Anyway**.
4. Enter your Mac's password, or use Touch ID, when asked.

#### macOS 12 Monterey to macOS 14 Sonoma

1. In Finder, open **Applications**.
2. Hold **Control** and click **Nabu** (or right-click it), then choose **Open**.
3. A message asks again, now with an **Open** button: click **Open**.

If there is no **Open** button, use **Open Anyway** instead: on macOS 13 and 14 in **System
Settings** → **Privacy & Security**, as for macOS 15; on macOS 12 in **System Preferences** →
**Security & Privacy** → **General**.

If more than an hour has passed and **Open Anyway** is gone, open Nabu from Applications again
to bring it back.

### Check the download (optional)

Each release has a `.sha256` file beside the `.dmg`. Put both in the same folder and run, in
Terminal:

```sh
shasum -a 256 -c Nabu_<version>_macos-universal.dmg.sha256
```

It prints `OK` when the file is the one that was published.

<!-- End of the copy. -->

## Report a bug

[Open an issue](https://github.com/ozrabal/nabu-releases/issues/new) in this repository. Say
which version of Nabu you have (Nabu → About Nabu) and which macOS, what you did, what you
expected and what happened instead. Never attach a document, backup or anything else from your
vault: an issue is public.
