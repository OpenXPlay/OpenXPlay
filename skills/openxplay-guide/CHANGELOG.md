<!--
SPDX-FileCopyrightText: 2026 OpenXPlay.org
SPDX-License-Identifier: CC-BY-4.0
Created by riko chen on 2026-10-29
-->

# Changelog

Every change to this skill raises `metadata.version` in `SKILL.md` and adds an entry here; the website build refuses a changed skill without both. MAJOR: older copies would give wrong or unsafe guidance (also raise `minimum-version`). MINOR: a new route, device or step. PATCH: wording and links.

## 0.8.10 (2026-12-04)

- Use MyLink and MyLife for OpenXPlay connection options and explain their partial compatibility with existing head-unit features.

## 0.8.9 (2026-12-02)

- Community links now use QQ group number 1095235109.

## 0.8.8 (2026-11-30)

- New Discord invitation link: <https://discord.gg/7RJbA8zsU>.

## 0.8.7 (2026-11-20)

- Community links now use QQ group number 627265786.

## 0.8.6 (2026-11-18)

- iPhone direct users now join the beta through https://openxplay.com instead of a TestFlight link.

## 0.8.5 (2026-11-17)

- The iPhone app TestFlight invitation is now https://testflight.apple.com/join/pQ8gus9P.

## 0.8.4 (2026-11-16)

- Community links now use QQ group 5, number 1126557464.

## 0.8.3 (2026-11-14)

- Community links now use QQ group 4, number 1135991362.

## 0.8.2 (2026-11-11)

- Community links now use QQ group 3, number 912159209.

## 0.8.1 (2026-11-08)

- Facts: uploaded logs are kept for at most 30 days.

## 0.8.0 (2026-11-05)

- New setup: iPhone direct, the OpenXPlay iPhone app in public beta on TestFlight, connects without a relay. The guide now picks between iPhone direct and a relay first.

## 0.7.0 (2026-11-04)

- Website: English pages now live at the root and Simplified Chinese pages under `/zh/`; update all page links. Older copies still work through the old English URL redirects.

## 0.6.3 (2026-11-04)

- Facts: Android 0.2.6 is the latest release; iPhone Low Data Mode check, explicit hotspot method in the setup guide, manual CarPlay size, custom screen width and manual view areas.

## 0.6.2 (2026-11-02)

- Wording: features are described by what they do and need, without test-status caveats.

## 0.6.1 (2026-11-02)

- Facts: MyLink is no longer marked experimental; MyLife and wireless display caveats removed.

## 0.6.0 (2026-11-02)

- Routes: MyLife and wireless display (DLNA, Miracast) as display routes, from Android app 0.2.5; both experimental and Android only.
- Facts: Android app 0.2.5 is the stable release; *MyLink* no longer marked experimental.

## 0.5.0 (2026-11-01)

- Linux relay 0.1.6 is described as a release, no longer as a pre-release; the Phicomm N1 device package is still a pre-release.
- MyLink: an Android 10 or later relay, or a Linux relay with two suitable Wi-Fi radios (a Phicomm N1 with a USB adapter); the stock UFI003 has one radio and offers the browser only.
- Tesla: the Linux 0.1.6 route next to the Android one; neither has been tested in a Tesla.
- Phicomm N1: its own guide (`phicomm-n1`). Its packages are in the Flasher's signed list; install by hand.
- Linux devices: requirements by route. Wired (USB) CarPlay is in 0.1.6, so a missing Bluetooth Classic rules out only wireless CarPlay. Identity files are the default source; a remote MFi server or an I2C or CH341 authentication chip can be used instead.
- Facts: Android beta 0.2.5-beta.1 (*Wireless display* selectable, *MyLink* unmarked); labels follow the installed version; the XPeng G6 results name their builds and what is still unconfirmed; audio plays over the car's Bluetooth by default.

## 0.4.1 (2026-11-01)

- Facts: the Flasher's signed list (beta, sequence 6) installs relay 0.1.6 on the UFI003 and the Phicomm N1; the facts still said 0.1.5~beta.2.

## 0.4.0 (2026-11-01)

- Linux relay 0.1.6: one Wi-Fi radio means the browser route only; MyLink (and both outputs) needs a second Wi-Fi adapter. The UFI003 is browser-only.
- Admin page names: `openxplay-car.local` on the relay's hotspot, `openxplay-admin.local` on the home network and the admin hotspot; the admin hotspot needs a second adapter.
- Facts: Android app 0.2.4 and Linux relay 0.1.6 (a release, no longer a pre-release). The Linux facts add the admin page's Home and Settings menus, wired CarPlay, removing paired devices and the HTTPS redirect, and fix the hotspot mode's name (*This relay’s hotspot*).

## 0.3.0 (2026-10-30)

- New *About OpenXPlay* section: introduces the project, who it is for, what it needs, where it stands, and the website (openxplay.org, English at openxplay.org/) when someone asks what OpenXPlay is.
- New *Community* section: whenever the user runs into a problem, the skill keeps helping and tells them they can join the community groups (QQ, WeChat, Discord), and what to include when they ask.

## 0.2.0 (2026-10-30)

- Renamed from openxplay-setup to openxplay-guide: the skill now lives in `skills/openxplay-guide/` and is mirrored at `openxplay.org/agents/skills/openxplay-guide/`. The old name stays as a stub that points installed copies and old links here.

## 0.1.0 (2026-10-29)

- First version: interviews the user about the car, iPhone, relay candidates and computer; recommends a route (Android phone, UFI003 or another arm64 Linux device; browser, MyLink or Tesla browser); assesses unlisted Linux devices; guides the setup step by step.
- Built-in safety rules: four risk levels with a consent card, typed device identifier for anything that erases, SHA-256 checks on every download, and the MFi identity, passwords and logs left to the user.
- Update check against GitHub (mirror on openxplay.org) at the start of a conversation; updates only after the user says yes.
