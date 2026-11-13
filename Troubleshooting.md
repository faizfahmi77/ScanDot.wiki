# Troubleshooting

## AR setup or camera unavailable

Confirm that the device supports ARCore and its Depth API, install or update Google Play Services for AR, and grant camera access. First-time AR setup may require internet. If the camera is unavailable, close other camera apps and retry.

## No new depth or tracking pauses

Try brighter, even lighting and move slowly sideways near textured, static surfaces. Return to a familiar view if tracking is lost. If depth remains unavailable, try the other depth setting. Device support does not guarantee usable results in every scene.

## Missing or distorted surfaces

Move around the subject with overlapping views. Avoid fast motion, reflective or transparent materials and moving objects. The fuller-depth option interpolates and can create inaccurate geometry; compare with the default mode. Neither option guarantees a complete model.

## Update or installation fails

An APK with a different signing key cannot update an existing installation of the same application ID. The current release is debug-signed. **Uninstalling removes private scans**, and the app currently has no in-app export. Review the [release notes](https://github.com/faizfahmi77/ScanDot/releases/tag/v0.3.0-preview.1) before changing builds.

## Reporting a problem

Open an [issue](https://github.com/faizfahmi77/ScanDot/issues) with the app version, device model, Android version, steps and the exact error. Don’t upload private scans or videos unless you intend to share them publicly.
