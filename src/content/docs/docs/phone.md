---
title: On your phone
description: Use Bazilion from your phone or tablet, step by step — Tailscale on both, one command on your computer, sign in on the phone, put it on the home screen and turn on notifications.
---

Bazilion runs on your computer. Your phone reaches it over [Tailscale](https://tailscale.com), a
private network between your own devices: nothing is opened to the internet, and only your
devices get through. There is no app to download: Bazilion is a web page that you put on the
home screen, and it notifies you while it is closed.

You need Bazilion running on a Mac or a Linux computer, a Tailscale account (it has a free plan
for personal use), and about ten minutes.

## 1. Tailscale on the computer and the phone

Install Tailscale on the computer that runs Bazilion and on your phone, from
[tailscale.com](https://tailscale.com/download), the App Store or Google Play, and sign in to the
same account on both.

## 2. Turn on HTTPS for your devices

In the [Tailscale admin console](https://login.tailscale.com/admin/dns), on the **DNS** page, turn
on **MagicDNS**, then press **Enable HTTPS** under **HTTPS Certificates**. Your computer's name and
the name Tailscale gave your network then appear in public certificate logs.

## 3. One command on the computer

In Bazilion on the computer, open **Setup → You and your devices**, **From other devices**. It shows the
command for this computer:

1. Copy it, paste it into Terminal and press Return. It prints an address that ends in
   `.ts.net`. If Tailscale answers with a link instead, open it and allow Serve.
2. Paste that address into **Address for other devices** and press **Save**. The card then reads
   **On**.

![The From other devices card on a Mac: the Tailscale command to run, and the address it printed, saved.](/screenshots/access.webp)

On a Mac with Tailscale's app, the command starts with the app's own path, as above; on Linux it
is `tailscale serve …`. Your computer keeps opening Bazilion at `http://127.0.0.1:22945` as before.

## 4. A token for the phone

Still under **Setup → You and your devices**, open **Signed in** and press **Add a token**. Give it a
name such as `iphone` and press **Create**. The token is shown once: copy it to the phone. Between a Mac and an iPhone on the same
Apple Account, copying on one and pasting on the other works; a password manager or AirDrop does
too.

Each device gets its own token, so that a lost phone is shut out on its own: **Revoke** on its row.

## 5. Open it on the phone

With Tailscale on, open the address in Safari (iPhone, iPad) or Chrome (Android) and sign in with
the token. Then put it on the home screen:

- **iPhone and iPad:** **Share**, then **Add to Home Screen**.
- **Android:** the menu, then **Install app** (or **Add to Home screen**).

From now on, open Bazilion from the home screen. It has a window of its own, stays signed in, and
on an iPhone or iPad only Bazilion opened from there can notify you.

## 6. Turn on notifications

In Bazilion on the phone, tap the person icon at the top right, then **Notify me on this
device**, and allow it when the phone asks.

<img src="/screenshots/phone-notify.webp" width="320" alt="On a phone: the menu of the person icon, open, with Notify me on this device under the theme choices." />

To try it, lock the phone, and on the computer press **Send a test** on the phone's row under
**Setup → You and your devices**, **Notifications**. From then on your phone is told when:

- an Agent waits for you: a question, a choice, something to approve;
- an Agent has finished what you asked it;
- a schedule's run ends, unless you made that schedule quiet (**Stop notifying me** in its menu
  under **Schedules**).

Nothing is sent while a Bazilion page is in front of you, on any device. Tapping a notification
opens Bazilion at that Agent, where you answer.

<img src="/screenshots/phone-waiting.webp" width="320" alt="On a phone: a Waiting for you strip with Quill and its question above the list of Teams." />

## If something does not work

- **"command not found" on a Mac:** use the command exactly as the card shows it, with the app's
  path. A Mac with Tailscale's command-line build instead has `tailscale` itself.
- **"Bazilion is not set to answer at this address":** the address under **Address for other
  devices** must be exactly what Tailscale printed: `https://`, the name, and nothing after it.
- **The phone cannot connect:** check that Tailscale is on, on both devices, and signed in to the
  same account.
- **No notification:** on an iPhone, open Bazilion from the home screen, not from a Safari tab,
  and check that notifications for Bazilion are allowed in the phone's settings.

[Private access](/docs/private-access/) has the rest: what is kept private and how, tokens and
sessions, what a notification carries through your phone's push service, a terminal on another
computer, and what to do when a device is lost.
