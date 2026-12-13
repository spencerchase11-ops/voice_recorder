# Voice Recorder – Classic

Support, the privacy policy and the open-source MP3 encoder of
[Voice Recorder – Classic](https://apps.apple.com/app/id6816329122), an iPhone app by
Sable Creek Software LLC.

## Support

Questions, problems or ideas: [open an issue](../../issues/new). Issues here are public,
so please leave out recordings and anything private.

## Privacy policy

See [PRIVACY.md](PRIVACY.md). In short, recordings stay on your device and the app collects
no data.

## LAME, the MP3 encoder

The app records MP3 with [LAME](https://lame.sourceforge.io) 4.0 (libmp3lame),
© 1999–2011 The LAME Project and others. LAME is licensed under the GNU Library General
Public License, version 2 or later ([`lame_mp3/src/lame/COPYING`](lame_mp3/src/lame/COPYING)).

- [`lame_mp3/`](lame_mp3) holds LAME's source exactly as the app uses it, unmodified (its
  checksum is in [`lame_mp3/src/lame/PATCHES.md`](lame_mp3/src/lame/PATCHES.md)). It also
  holds the build files and the small wrapper that connects LAME to the app (MIT,
  [`lame_mp3/LICENSE`](lame_mp3/LICENSE)).
- On iPhone, the app links LAME as its own library, `lame_mp3.framework`.
- Every App Store release is tagged here (`v1.0.0`, `v1.1.0`, …), so the LAME source of
  each published version stays available.

### Building the app with a changed LAME

To rebuild a published version of the app with your own changed LAME,
[open an issue](../../issues/new) naming the version. Sable Creek Software will provide, at
no charge, the app's object code or source code for that version: what you need to link it
with a modified LAME, as section 6 of the LGPL requires. This offer is valid for at least
three years after a version was last offered on the App Store.

Versions 1.0.0 and 1.1.0 say in their About dialog that the app's source is at this address.
It is now provided on request, as above.

You may modify the app for your own use and reverse-engineer it to debug such
modifications.
