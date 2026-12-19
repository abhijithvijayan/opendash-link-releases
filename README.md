# OpenDash Link releases

Signed release builds of **OpenDash Link**, the part of
[OpenDash](https://github.com/abhijithvijayan/opendash) that carries
over-the-air updates: a second route to OpenDash's updates, for where the
usual one is blocked.

You do not need to download anything from here. OpenDash and the
[OpenDash Companion](https://github.com/abhijithvijayan/opendash-companion)
install OpenDash Link and keep it up to date by themselves, from this
repository's releases.

Each release holds:

- `opendash-link-<version>.apk`, signed with the same key as OpenDash;
- `link-release.json`, which names the APK, its build number and its SHA-256.

OpenDash and the companion install an APK only when it matches that checksum
and is signed with OpenDash's key.

This repository holds release files only. OpenDash Link's source is not
public. The licence notices of the third-party code inside it are in the app
(Android's app info for OpenDash Link → Open → Licences).

Problems with over-the-air updates: please report them on
[OpenDash's issues](https://github.com/abhijithvijayan/opendash/issues).
