# Getting Started

## Requirements

- Android 8.0 or newer on a device that supports ARCore and its Depth API.
- Google Play Services for AR and camera access. Initial AR setup may require an internet connection.
- Enough free storage for saved models.

Download the APK from the [preview release](https://github.com/faizfahmi77/ScanDot/releases/tag/v0.3.0-preview.1). It is a **debuggable, debug-signed preview**, intended for testing. The release page includes a SHA-256 checksum and signing limitations.

## Create a scan

1. Open ScanDot, name the scan and tap **Start scan**.
2. Grant camera access and complete AR setup if prompted.
3. Tap **Start**, then move slowly around a static subject in good light.
4. Tap **Save**, then open the model from **Results**.

The optional fuller-depth mode interpolates depth and can distort surfaces. Both modes can have gaps and drift; neither provides validated measurements.

Scans are stored in private app storage. **Uninstalling the app deletes them**, and the current preview has no in-app scan export. An APK signed with a different key cannot update this preview in place.
