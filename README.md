# Escrow signer check on Flutter

Verifies signers before releasing escrow documents. Built for Flutter in Dart.

A live selfie during the session is matched to the ID uploaded earlier, then docs unlock.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Running it

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## Worth knowing

The gallery lives on the device, so enrolled faces are gone after an uninstall.

## Related

If you'd rather not wire each step up by hand, FaceOnLive's [idv-agent](https://github.com/faceonlive/idv-agent) packages ID + face + liveness into one flow.

Small PRs welcome. Nothing here is set in stone.
