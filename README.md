# Malody-AudioCapture

GitHub Actions workflow to patch a user-supplied Malody 4.3.7 APK so Android's playback-capture policy permits compatible screen recorders to capture game audio.

## Build

1. Upload the original APK as a GitHub Release asset (do not commit a large APK to git).
2. Copy the asset's **direct download URL** (the URL should end in the APK filename).
3. Open **Actions → Build Malody Audio Capture → Run workflow**.
4. Paste the direct HTTPS URL into `source_url` and start the workflow.
5. When the run succeeds, open its **Artifacts** section and download `Malody-4.3.7-AudioCapture`.

The workflow decodes the APK, sets `android:allowAudioPlaybackCapture="true"` on the application element, rebuilds, zipaligns, signs with a generated test key, verifies the signature and ZIP integrity, then uploads the APK as a workflow artifact.

## Important limitations

- This changes the APK signature. Uninstall the original Malody first if Android rejects an in-place update because the signing certificates differ. Back up charts, skins, and game data before uninstalling.
- This manifest change only opts the app into Android playback capture. It cannot guarantee capture if Malody's FMOD/BASS audio output uses an incompatible audio usage or the recorder/device firmware blocks capture.
- The workflow does not change target SDK, game code, chart data, or skins.
- The signing key is generated per run and is not retained. Each build therefore has a different signature; future updates may require uninstalling the prior modified build.
- Use only an APK you are authorized to modify and redistribute.
