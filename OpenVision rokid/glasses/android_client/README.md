# RV101 Android client

The V2 client was split into a separate project named `openvision-rokid-glasses-app`. This folder contains integration notes only. It has no Gradle project or APK. The [legacy Android tree](../../../legacy_quarantine/2026-04-29/RokidVideoStream/) predates V2.

See the [client contract](../../../docs/openvision/18_ROKID_APP_RUNTIME_CONTRACT.md), [backend schemas](../../shared/schemas/) and [browser simulator](../../jetson/web_ui/static/simulator/). If you have a separate checkout, point `OPENVISION_GLASS_APP_REPO` at its root for the optional [source check](../../jetson/tests/test_glasses_android_source.py).

When the app and backend are sibling checkouts, the following command sets the backend path from the app directory.

```bash
export OPENVISION_BACKEND_REPO="$(cd ../openvision-rokid && pwd)"
```
