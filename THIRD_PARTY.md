# License scope and third-party components

The maintainer licenses original OpenVision Rokid V2 code and documentation under the [Apache License, Version 2.0](LICENSE). This covers the maintainer's work under [OpenVision rokid](OpenVision%20rokid/), [V2 design notes](docs/openvision/) and the accompanying first-party V2 guides.

The grant excludes [legacy_quarantine](legacy_quarantine/), [archived plans](docs/archive/), [reference material](docs/reference/), third-party excerpts, trademarks, device firmware, external Android client code and model assets. Check their respective permissions before copying them. The older Android bundle includes Gradle wrapper scripts with Apache-2.0 notices, a wrapper JAR and launcher artwork. Keep those notices intact. No blanket license for the legacy tree is provided here.

| Integration | What to check before distribution |
| --- | --- |
| [Python service dependencies](OpenVision%20rokid/jetson/agent/requirements.txt) | FastAPI, Uvicorn, aiortc, WebSocket clients, HTTPX, Pillow and transitive packages retain their own licenses. Review the versions and binary distributions you ship. |
| [Optional perception dependencies](OpenVision%20rokid/jetson/perception/face_identity_requirements.txt) | Check NumPy, OpenCV and the specific face models independently. |
| [DeepStream worker](OpenVision%20rokid/jetson/perception/openvision_jetson/deepstream_yolo26_worker.py) | Obtain compatible NVIDIA software, YOLO weights, parser, labels and engine separately. Verify model provenance and redistribution rights for each artifact. |
| Media and cloud services | Review codec and FFmpeg build terms for your distribution. OpenAI and any external service accounts are governed by their providers' terms. |

The public history identifies a single author account for the original export. That record alone cannot establish ownership of third-party assets. This inventory covers the main integration boundaries and is not a complete dependency audit.
