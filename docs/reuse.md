# Reuse V2 without glasses

Run these examples inside `OpenVision rokid` after the [Python setup](../README.md#installation-guide). They use synthetic inputs. No server, provider account or model download is needed.

The [package initializer](../OpenVision%20rokid/jetson/agent/openvision_jetson/__init__.py) extends the Python search path to sibling modules. Keep the original directory layout. The registry also loads manifests and a shared schema by relative path.

## Turn detections into direction cues

Supply an object's box as left, top, right and bottom coordinates. Reuse a track ID to associate observations in the same session.

```bash
PYTHONPATH=jetson/agent python - <<'PY'
from openvision_jetson.event_store import InMemoryEventStore
from openvision_jetson.perception_graph import PerceptionGraph

graph = PerceptionGraph(events=InMemoryEventStore())
for x in (20, 240, 500):
    snapshot = graph.update_snapshot(
        session_id="demo", source="synthetic", width=640, height=480,
        detections=[{"label": "cup", "track_id": "c1", "confidence": 0.9,
                     "bbox": [x, 100, x + 120, 350]}],
    )
    print(snapshot["objects"][0]["zone"])
PY
```

Expected zones are `left_front`, `front` and `right_front`. Box size and position are heuristics. They do not measure real distance. For noisy detections, see the [stabilizer tests](../OpenVision%20rokid/jetson/tests/test_yolo26_live_stabilizer.py).

## Validate a tool request offline

```bash
PYTHONPATH=jetson/agent python - <<'PY'
from openvision_jetson.skill_registry import SkillRegistry

registry = SkillRegistry()
print(registry.validate_args("object_counter", {}))
print(registry.validate_args("object_counter", {"question": "How many cups?"}))
PY
```

The first call reports a missing question. The second returns an empty error list. Neither executes the skill. Compare the [manifest](../OpenVision%20rokid/jetson/skills/manifests/object_counter.json) with the [validation tests](../OpenVision%20rokid/jetson/tests/test_skill_registry.py).

## Other starting points

- [PCM signal tests](../OpenVision%20rokid/jetson/tests/test_audio_signal.py) generate silent and non-silent chunks to exercise energy metrics and buffering.
- [Display command tests](../OpenVision%20rokid/jetson/tests/test_display_command_gateway.py) show how to represent a HUD response independently of an optical display.
- [Replay tests](../OpenVision%20rokid/jetson/tests/test_session_replay.py) construct in-memory fixture data. With your own synthetic replay, use `python scripts/export_session_replay.py --input-replay example.json --no-write` to score it offline. Supply the file yourself. Keep real exports private.
- [JSON schemas](../OpenVision%20rokid/shared/schemas/) provide language-independent examples of the messages exchanged by components.
