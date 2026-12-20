# What the public V2 export contains

This inventory follows the public source at [8309d40](https://github.com/tranquocnhat94/openvision-rokid/commit/8309d4050528b7d0d49d81d04351139b13761f22). The [design index](openvision/00_INDEX.md), mirrored planning notes and historical task lists include ambitions beyond the code.

| Area | Evidence | Status |
| --- | --- | --- |
| Backend | [Service and control plane](../OpenVision%20rokid/jetson/agent/openvision_jetson/), [tests](../OpenVision%20rokid/jetson/tests/) | Implemented session management, event store, routing, HTTP and WebSocket endpoints. |
| Tool execution | [12 manifests](../OpenVision%20rokid/jetson/skills/manifests/), [registry and executor](../OpenVision%20rokid/jetson/skills/openvision_jetson/), [Vietnamese route tests](../OpenVision%20rokid/jetson/tests/test_realtime_vietnamese_routes.py) | Implemented dispatch and validation. Mocked language tests cannot establish live recognition quality. |
| Media and display | [Media gateway](../OpenVision%20rokid/jetson/media_gateway/openvision_jetson/), [HUD](../OpenVision%20rokid/jetson/hud_authority/openvision_jetson/), [WebRTC bridge](../OpenVision%20rokid/jetson/simulator_bridge/openvision_jetson/) | Backend and browser adapters present. The [V2 Android source](../OpenVision%20rokid/glasses/android_client/README.md) lives separately. |
| Visual skills | [Skill tests](../OpenVision%20rokid/jetson/tests/test_skill_executor.py), [cloud gateway](../OpenVision%20rokid/jetson/cloud_gateway/openvision_jetson/) | Experimental counting, scene description, target search and text reading. Some answers need provider-backed visual evidence. No validated standalone OCR benchmark. |
| Perception and identity | [Detector and identity adapters](../OpenVision%20rokid/jetson/perception/openvision_jetson/) | Perception graph and stabilizer implemented. Live detection, face matching and Immich integration depend on external services or assets. |
| Evaluation | [Replay and scoring](../OpenVision%20rokid/jetson/agent/openvision_jetson/session_replay.py), [export script](../OpenVision%20rokid/scripts/export_session_replay.py) | Implemented offline scoring. The public fixture directory contains guidance only. |
| Longer-term goals | [Reality Radar design](openvision/10_REALITY_RADAR_MVP.md), [roadmap](openvision/13_ROADMAP_AND_PR_SEQUENCE.md) | No end-to-end Reality Radar or general coaching product in this snapshot. |

## Device evidence

[Device notes](openvision/rv101_adb/01_verified_device_state.md) identify the RV101. [Engineering notes](../PROJECT_MEMORY.md#current-runtime-status) record the JPEG and H.264 observations in the README. [Historical status](../ROKID_CURRENT_STATE.md#active-v2-status) describes the difference between a USB tunnel and the intended network route. These summaries lack raw traces for independent verification. A successful short trial gives no assurance of sustained throughput, optical readability or thermal stability.

## Reading older material

The [earlier inventory](openvision/17_REPO_INVENTORY.md) predates the May sync. Some plans still refer to unimplemented adapters, the previous directory layout or future releases. Use [the current workspace](../OpenVision%20rokid/) for source paths. The [older Android and backend projects](../legacy_quarantine/) are kept for comparison and have a separate [licensing scope](../THIRD_PARTY.md).
