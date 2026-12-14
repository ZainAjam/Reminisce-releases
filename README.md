# Reminisce

Relive the photos and videos in your Plex library on TV, phone and tablet.

For personal and family use. Reminisce is an unofficial app. It is not made, endorsed or
supported by Plex.

This repository holds public releases only, not the source code.

## Screenshots

The pictures and names are stand-ins, drawn for these screenshots. No real photos are shown.

### Android TV

| Moments | Timeline |
| --- | --- |
| <img src="screenshots/tv-moments.png" alt="Moments on a TV" width="420"> | <img src="screenshots/tv-timeline.png" alt="Timeline on a TV" width="420"> |

### Phone

| Moments | Timeline | Share |
| --- | --- | --- |
| <img src="screenshots/phone-moments.png" alt="Moments on a phone" width="240"> | <img src="screenshots/phone-timeline.png" alt="Timeline on a phone" width="240"> | <img src="screenshots/phone-share.png" alt="Sharing a photo from a phone" width="240"> |

### Tablet

| Moments | Timeline |
| --- | --- |
| <img src="screenshots/tablet-moments.png" alt="Moments on a tablet" width="360"> | <img src="screenshots/tablet-timeline.png" alt="Timeline on a tablet" width="360"> |

## Features

**Rediscover**

- Moments from this day and the days around it in earlier years, this month, milestones,
  videos, busy days and a daily surprise, in rows you can rearrange
- Albums shared by everyone on your server, created and deleted by its owner, which you can
  also show as rows of Moments
- Favourites, kept separately for each account

**Browse and watch**

- A timeline with **Jump to year** and newest or oldest first, or your folders as they are on
  the server
- A photos or videos filter
- Full-screen photos and videos; videos your device can't play are converted by your server
- Long-press a video that has several versions on your server to play any of them
- File details for any photo or video: folder, size, dimensions, dates and camera settings

**Share**

- Share a photo or video as a link or as the file itself, to another Reminisce device on your
  network, chosen from a scrolling list
- On phones and tablets, share either one to other apps, or download to your gallery
- Cast from your phone or tablet to a Chromecast or a TV with Cast built in
- Optionally receive shares while the app is closed

**Your household**

- A profile for each person in your Plex Home, with their Plex PIN if they have one, and
  separate sign-ins for friends
- Sign in with Google on phones and tablets, through Plex's sign-in page, or with a link code;
  a TV uses a link code
- Check for a newer version from Settings, and download and install it there

Most options are one press away: hold **OK** on a TV, or touch and hold on a phone or tablet.

## Requirements

- Android TV, phone or tablet with Android 8.0 or later
- A Plex account and a Plex Media Server with a photo library

## Download

Get the latest APK from [Releases](https://github.com/ZainAjam/Reminisce-releases/releases).
The current version is **1.2.0**.

## Install

Download `Reminisce-1.2.0-release.apk` and sideload it. Android may ask you to allow installs
from the app you opened it with.

If you already have a test copy signed with a different key, uninstall it first, then sign in
again.

From 1.2.0, **Settings > Check for updates** installs later versions for you. The first time,
the device asks you to allow Reminisce to install apps. From 1.1.0 or earlier, install 1.2.0
by hand.

Receiving shares while the app is closed is off to begin with. To use it, turn on **Receive
shares when closed** in Settings. For share pop-ups on Android TV, also allow Reminisce to
display over other apps.

## Privacy

- Servers are reached over HTTPS only. Your Plex sign-in is encrypted on the device.
- On phones and tablets you sign in on Plex's own page; the app never sees your password.
- Messages and files sent between Reminisce devices on your network aren't encrypted.
- A file is only transferred once it is accepted on the other device.
- Google's Cast library sends usage data to Google.
- **Check for updates** asks GitHub for the list of releases, and downloads a newer one from
  GitHub, only when you press it.
