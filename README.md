# Open Play — Update channel

Public distribution metadata for Open Play. The Android source code remains in a separate private repository.

## Metadata endpoint

The app reads:

`https://raw.githubusercontent.com/ariehmahoukou-web/open-play-updates/main/latest.json`

Schema:

```json
{
  "versionCode": 2,
  "versionName": "0.2.0",
  "apkUrl": "https://github.com/ariehmahoukou-web/open-play-updates/releases/download/v0.2.0/Open-Play-v0.2.0.apk",
  "sha256": "64-character-lowercase-hex-digest",
  "releaseNotes": "What's new",
  "mandatory": false
}
```

Do not publish placeholder metadata as a real release. The APK must be signed with the permanent release keystore. All updates must keep the same application ID (`com.openplay.audio`) and signing certificate, and increase `versionCode`.

## Release checklist

1. Run unit tests and assemble the release variant in the private source repository.
2. Sign with the protected release keystore.
3. Verify the APK signature and calculate its SHA-256.
4. Attach the APK to a GitHub Release in this repository.
5. Update `latest.json` with the exact release URL, version and digest.
6. Test update detection, download, digest verification and Android package-installer handoff on a physical device.

Open Play's local audio playback and library must remain available offline. Only metadata checks and APK downloads require internet. Android requires the user to confirm installation; silent self-installation is not supported for an ordinary app.
