# Local setup

Start with the [installation steps](../README.md#installation-guide). Run commands inside `OpenVision rokid` with the virtual environment active. Use a clean shell without cloud credentials.

```bash
python -m pip install -r jetson/agent/requirements.txt
./scripts/check_v2.sh
./scripts/run_v2_local.sh
```

The [test script](../OpenVision%20rokid/scripts/check_v2.sh) compiles Python sources and runs unittest discovery. A [source check](../OpenVision%20rokid/jetson/tests/test_glasses_android_source.py) can skip when the separate RV101 project is absent. If you already have that source, set `OPENVISION_GLASS_APP_REPO` to its root.

The [launcher](../OpenVision%20rokid/scripts/run_v2_local.sh) starts Uvicorn in the foreground. In another terminal, check the service without starting a media session.

```bash
curl -fsS http://127.0.0.1:8765/api/health
curl -fsS http://127.0.0.1:8765/api/skills
```

The console is at `/` and the browser harness at `/simulator/`. Starting an interactive session may request microphone permission and use cloud services. A phone needs its own reachable, secure origin. Loopback on the phone points to the phone itself. Use Ctrl+C to stop the server.

## Configuration

The launcher inherits exported variables. It does not load a root `.env`. For example, run `OPENVISION_PORT=8766 ./scripts/run_v2_local.sh` if port 8765 is busy and adjust your URLs accordingly.

| Setting | Purpose |
| --- | --- |
| `OPENVISION_HOST`, `OPENVISION_PORT` | The launcher defaults to `127.0.0.1` and `8765`. |
| `OPENAI_API_KEY_FILE` | Optional backend-only credential file for cloud use. A directly exported `OPENAI_API_KEY` takes precedence. |
| `OPENVISION_REALTIME_MODEL` | Select a model available to your provider account. Stored defaults reflect the original experiment. |
| `OPENVISION_CLOUD_VERIFY_ENABLED` | Leave off to avoid sending image evidence for remote verification. This setting is separate from voice. |
| `OPENVISION_RV101_TCP_INGEST` | Leave off for local study. The device path uses separate video and audio ports. |
| `OPENVISION_YOLO26_MODE` | Keep disabled without an independent detector. |
| `OPENVISION_RV101_STREAM_RECORDING` | Keep off for local study. |

The [Jetson template](../OpenVision%20rokid/ops/openvision.env.example) includes host-specific options. Adapt a private copy at `ops/openvision.env` only for a deployment. The [systemd unit](../OpenVision%20rokid/ops/systemd/openvision-jetson.service) reads that file and uses different network defaults. Replace the sample account, paths and hosts together. The deployment helper synchronizes with deletion and restarts services. It is unnecessary for local experiments.
