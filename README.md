# OpenVision Rokid

**A wearable AI research prototype for Rokid RV101 glasses and NVIDIA Jetson Orin Nano.** The public V2 repository includes a Python backend, a browser simulator and reusable components for computer vision, voice interaction and head-up displays.

[Try it without glasses](#quick-start) · [Reuse a component](docs/reuse.md) · [Implementation and evidence](docs/implementation.md) · [Change history](CHANGELOG.md)

## Project Overview

Imagine asking, “How many cups are on the table?” The conversation model can request a count. The edge computer checks the request, looks for recent detections and can ask the client for a fresh image. The result can appear on the glasses as a short answer. If the evidence is insufficient, the software can report that gap.

The [object counter manifest](OpenVision%20rokid/jetson/skills/manifests/object_counter.json) and [executor](OpenVision%20rokid/jetson/skills/openvision_jetson/skill_executor.py) show how that interaction is represented in code.

## Project Status

This public research project is open to issues, contributions and independent experiments. The V2 snapshot documents what was built and what others can reuse. There is no fixed release schedule.

**The V2 Android client is separate.** This checkout contains its [integration notes](OpenVision%20rokid/glasses/android_client/README.md) and backend protocol. The older Android project in [legacy_quarantine](legacy_quarantine/README.md) belongs to a previous design.

## Research Motivation

Smart glasses have limited battery life, camera time and display space. The research explored how much work could move off the glasses while keeping the wearer in control of capture. Three questions shaped the implementation.

- Can a voice request trigger a single image or a short stream only when needed?
- Can edge AI turn changing detections into a stable direction cue for a small display?
- Can developers trace a wrong answer back to a tool request, missing evidence or a late frame?

## Key Features

| Component | What the public code does |
| --- | --- |
| [FastAPI backend](OpenVision%20rokid/jetson/agent/openvision_jetson/fastapi_app.py) | Manages sessions, exposes HTTP and WebSocket routes and serves the operations console. |
| [OpenAI Realtime API bridge](OpenVision%20rokid/jetson/realtime_agent/openvision_jetson) | Relays conversation audio and handles tool calls. Jetson validates calls against local policy and skill definitions. |
| [Media gateway](OpenVision%20rokid/jetson/media_gateway/openvision_jetson) | Handles snapshot, burst and time-limited video commands, H.264 video streaming and PCM audio ingest over TCP. |
| [WebRTC simulator](OpenVision%20rokid/jetson/web_ui/static/simulator) | Provides a browser client to explore media requests and display responses without an RV101. |
| [Perception](OpenVision%20rokid/jetson/perception/openvision_jetson) | Tracks detections over time, assigns approximate zones and filters unstable boxes. Optional YOLO26 and NVIDIA DeepStream integration requires external assets. |
| [Display and evaluation](docs/reuse.md) | Builds compact HUD scenes, records events and scores session replays. |

## System Architecture

```mermaid
flowchart TB
    Glasses["Rokid RV101 · separate Android client"]
    Browser["Browser simulator"]
    Realtime["OpenAI Realtime API"]
    subgraph Edge["Jetson or local Python host"]
        API["FastAPI · sessions and media"]
        Bridge["Realtime bridge"]
        Tools["Tool server and skill executor"]
        Graph["Perception graph"]
        Output["Media and display commands"]
        Gateway["Cloud gateway"]
    end
    Glasses -->|"WebSocket control · H.264 and PCM over TCP"| API
    Browser -->|"WebRTC and HTTP"| API
    API <--> Bridge
    Bridge <-->|"Audio and tool events"| Realtime
    Bridge <--> Tools
    Tools <--> Graph
    Detector["Optional DeepStream and YOLO26"] --> Graph
    Tools --> Output
    Output --> Glasses
    Output --> Browser
    Tools --> Gateway
    Gateway -.->|"Approved visual evidence"| Vision["Optional vision provider"]
```

The camera starts on a media command. Microphone capture has a separate lifecycle and may start with a conversation. Local speech transcription is an optional diagnostic. The [architecture notes](docs/openvision/02_SYSTEM_ARCHITECTURE.md) describe the wider design.

## Hardware Requirements

A development computer is enough for the offline examples and local backend. The original wearable setup used an RV101, a Jetson Orin Nano and a private network. Hardware inference additionally needs compatible NVIDIA software and model files. The repository supplies no trained weights or TensorRT engines.

## Software Requirements

- Git and Python 3.12 with `venv` and `pip` for the documented setup. Commands assume a POSIX shell.
- [Backend requirements](OpenVision%20rokid/jetson/agent/requirements.txt) for FastAPI and WebRTC. The offline example below uses the Python standard library.
- A browser with WebRTC and microphone support for interactive simulation. Cloud sessions require separate provider access and can incur charges.

## Installation Guide

```bash
git clone https://github.com/tranquocnhat94/openvision-rokid.git
cd "openvision-rokid/OpenVision rokid"
python3.12 -m venv .venv
source .venv/bin/activate
```

Stay in this directory for the examples. The space in `OpenVision rokid` is part of the folder name.

## Quick Start

Turn a synthetic bounding box into a direction cue. This uses no camera, server, network connection, GPU or API key.

```bash
PYTHONPATH=jetson/agent python - <<'PY'
from openvision_jetson.perception_graph import compute_bbox_zone

box = [480, 120, 620, 430]
print(compute_bbox_zone(box, frame_width=640, frame_height=480))
PY
```

Expected output is `right_front`. Try changing the box or [passing a sequence of detections](docs/reuse.md). The [zone tests](OpenVision%20rokid/jetson/tests/test_perception_graph.py) show how the function treats malformed input.

For the backend, install its dependencies and start the loopback server.

```bash
python -m pip install -r jetson/agent/requirements.txt
./scripts/run_v2_local.sh
```

Open `http://127.0.0.1:8765/` or inspect `/api/health` and `/api/skills`. Stop with Ctrl+C. See the [setup guide](docs/setup.md) for tests, configuration and the simulator.

## Configuration

The local launcher reads the process environment. No environment file is required. The [deployment example](OpenVision%20rokid/ops/openvision.env.example) is for an operator-managed host. Review its network bindings and paths before use. Keep credentials on the backend and out of the browser, glasses and Git.

## Performance and Benchmarks

The [V2 engineering notes](PROJECT_MEMORY.md#current-runtime-status) report one 640 × 480 JPEG snapshot with 796 ms capture time and 526 ms upload time. A separate USB-tunneled H.264 preview trial recorded 117 input frames, 115 decoded frames and 4 JPEG previews.

These are individual historical observations. The public export lacks the underlying recordings and a repeatable benchmark dataset. It establishes no typical latency, sustained FPS, detection accuracy or battery life. See [evidence and limits](docs/implementation.md#device-evidence).

## Supported Devices

| Target | Scope of support |
| --- | --- |
| Development computer | Offline Python components and backend tests. |
| Browser or iPhone | WebRTC harness. Permissions, browser support and a secure origin matter. |
| NVIDIA Jetson Orin Nano | Original edge host. Deployment templates require local adaptation. |
| Rokid RV101 | Historical device observations and backend integration. A matching client must be supplied separately. |

## Known Limitations

- The full wearable setup cannot be assembled from this repository alone. Long-duration thermal, battery and normal-network reliability remain unverified.
- Scene description, text reading, counting and target finding are prototypes. Results depend on the available detector or permitted cloud evidence.
- Identity and memory experiments involve sensitive data. Use synthetic inputs. The prototype is unsuitable for safety-critical guidance or identity decisions.
- Earlier roadmaps include unfinished ideas such as Reality Radar and task coaching. Consult the [source inventory](docs/implementation.md) for their status.

## Contributing

Small documentation corrections and reproducible examples are useful. Review the [contribution guide](CONTRIBUTING.md) and [security policy](SECURITY.md) before sharing a report or patch.

## License

The maintainer's original V2 code and documentation are available under the [Apache License 2.0](LICENSE). The grant excludes legacy material and third-party assets. See [license scope and dependencies](THIRD_PARTY.md) before redistributing a component.
