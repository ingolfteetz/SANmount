---
title: NetBlock Privacy Policy
---

# NetBlock Privacy Policy

[Deutsche Fassung](datenschutz.md) · Last updated: 26 December 2026

**In short:** NetBlock collects no data about you. It has no account, no advertising, no analytics and no tracking. It connects only to the storage servers you enter yourself.

## What NetBlock stores on your Mac

| What | Where |
|---|---|
| Your list of volumes: name, type, server address, port, volume name, user names for sign-in, options | `~/Library/Containers/com.nvme-macos.NVMeoFInstaller/Data/Library/Application Support/NetBlock/volumes.json` |
| Sign-in secrets (CHAP) | Your macOS keychain, never in the settings file |
| This Mac's iSCSI and NVMe names, and the version of the installed driver | NetBlock's preferences on this Mac |
| Practice volumes, if you add one, including the files you put on them | `~/Library/Containers/com.nvme-macos.NVMeoFInstaller/Data/Library/Application Support/NetBlock/Practice` |

None of this is sent to the developer.

## What NetBlock sends to your storage server

When you search for volumes or connect to one, NetBlock sends the server you entered:

- **This Mac's iSCSI or NVMe name.** Servers use it to decide who gets access. The iSCSI name NetBlock creates contains up to 16 letters and digits of your computer's name plus a random part. The NVMe name is random. You can change both in NetBlock's settings.
- **Sign-in information,** if you switched sign-in on. The secret itself is not transmitted, only a response calculated from it.
- **The contents of the volume** that you or your apps read and write.

If the server answers that a volume is at another address, NetBlock connects to that address.

What the server records is up to whoever runs it.

**Not encrypted:** iSCSI and NVMe over TCP as used by NetBlock do not encrypt the connection. Use NetBlock on a network you trust, or through a VPN.

## Practice volumes

A practice volume is served by NetBlock itself and can be reached only from the same Mac. Its data does not leave your Mac.

## Permissions

- **Driver:** lets macOS show network volumes as ordinary disks. You allow it once in System Settings.
- **Local network:** needed to reach the storage servers on your network.

## Log messages

NetBlock and its driver write technical messages, for example about the driver's installation, to the macOS system log on your Mac. NetBlock does not send them to anyone.

## Apple and GitHub

If you get NetBlock from the App Store, Apple processes the download under [Apple's privacy policy](https://www.apple.com/legal/privacy/). If you have agreed in macOS to share crash and usage data with app developers, Apple may pass on such reports.

This page is hosted by GitHub, which processes data about visits under the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Deleting your data

- **Remove a volume** in NetBlock: deletes its settings and its secrets. For a practice volume it also deletes the volume's files. Data on a server is not touched.
- **Remove everything:** remove all volumes in NetBlock, choose **Remove Driver** in the settings, quit NetBlock, then delete the app and the folder `~/Library/Containers/com.nvme-macos.NVMeoFInstaller`.

## Changes and questions

If NetBlock's handling of data changes, this page changes with it. Earlier versions remain visible in the repository's history.

Questions: [open an issue on GitHub](https://github.com/ingolfteetz/NetBlock/issues). Issues are public, so please do not include secrets or personal data.
