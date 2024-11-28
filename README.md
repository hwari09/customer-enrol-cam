# Customers and faces: guided enrolment

A guided capture screen that coaches the customer into a good enrolment photo before saving them.

## If it doesn't work

| Symptom | Likely cause |
|---|---|
| "no licence" in logcat | `face.license` is missing from `local.properties` |
| Build cannot find the SDK classes | the aar is not in `app/libs/` |
| Everything is rejected as not live | testing on an emulator or a photo of a screen; use a real phone and a real face |
| Slow or frozen UI | an engine call is running on the main thread; use `FaceEngine.worker` |
| Right person keeps failing | lighting, or an enrolment photo that is old or blurry. Treat a pass as supporting evidence, never as authorisation by itself. |

## Setup

1. Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android (plus the capture module for the guided screen) and drop it in `app/libs/`.
2. Request a licence with your device's machine code (`FaceSdk.machineCode(context)`), then add `face.license=...` to `local.properties`.
3. Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24.
4. Use a physical device; liveness needs a real camera.
5. Tap *Start enrolment*, follow the oval, then fill in the name and the account no. on the review panel.

## Notes

Built on the on-device FaceOnLive SDK ([Android SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)). Nothing is uploaded for the check itself.

For the server-side version of this whole flow, see https://github.com/faceonlive/idv-agent.
