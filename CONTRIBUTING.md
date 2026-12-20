# Contributing to OpenVision Rokid

The repository is open to issues and pull requests. Useful contributions include clearer setup steps, reproducible examples, corrections to historical claims and small fixes with regression tests. Review time and releases are unscheduled.

1. Check the [implementation map](docs/implementation.md) and work from a branch based on `main`. Keep each patch focused. Keep legacy code separate.
2. Give the commit, operating system, Python version and minimal steps to reproduce a problem. Identify whether the evidence came from a fixture, a browser or physical hardware.
3. For backend changes, follow the [setup guide](docs/setup.md) and run `./scripts/check_v2.sh` inside `OpenVision rokid`. Include failures and skips. For documentation, verify links and examples against tracked files.
4. Preserve the existing boundaries. Jetson validates tool calls, commands control capture and HUD output, and cloud visual requests go through the gateway.
5. Review the staged diff for personal data and deployment details. Use synthetic examples. See [SECURITY.md](SECURITY.md) for confidential reports.

Submit only material you have the right to contribute. Original V2 contributions are covered by [Apache-2.0](LICENSE). Identify any third-party material and its terms.
