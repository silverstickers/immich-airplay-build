# Immich with AirPlay external display

Builds the Immich iOS app with the external-display patches from
[immich-app/immich#33885](https://github.com/immich-app/immich/pull/33885) applied,
as an unsigned `.ipa` that can be sideloaded with a free Apple ID.

While Screen Mirroring is on, opening a photo or video shows it full-screen on the
TV instead of the mirrored app UI. Swipes and pinch zoom on the device follow on the TV.

The patches in `patches/` are the 11 commits of that PR by its author, rebased onto
the Immich release named in `patches/BASE`, plus one change that keeps the login
session out of the App Group so it survives free-account signing. Immich is
AGPL-3.0, and so are these patches.

## Build

Actions → **Build unsigned IPA** → **Run workflow**. Pick the Immich tag that
matches your server. The run takes a while and leaves `Immich-AirPlay.ipa` as an
artifact on the run page.

## Install on an iPad or iPhone from Windows

1. Install iTunes and iCloud from Apple's website (not the Microsoft Store versions), then [Sideloadly](https://sideloadly.io).
2. Connect the device by USB and tap **Trust**.
3. Drag `Immich-AirPlay.ipa` into Sideloadly, enter an Apple ID, press **Start**.
4. On the device: Settings → General → VPN & Device Management → trust the developer profile.
5. On the device: Settings → Privacy & Security → Developer Mode → on, then restart.

A free Apple ID signs for 7 days. Repeat step 3 with the same Apple ID before it
expires; the app keeps its data.

## Use

Control Center → Screen Mirroring → pick the Apple TV, then open a photo in
**Immich AirPlay**.

## Differences from the App Store app

- Installs next to it as a separate app with its own login.
- No share extension and no home screen widget.
- `my.immich.app` links and Wi-Fi-name based server switching do not work.

## Updating to a newer Immich release

Run the workflow with the new tag. If the patches no longer apply, they need
rebasing onto that tag; update `patches/` and `patches/BASE`.
