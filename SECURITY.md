# Security policy

This research prototype has no release branch with guaranteed security updates. The public V2 code on `main` is the reference for reports. Legacy experiments are retained for study.

## Report a concern privately

Use **Report a vulnerability** on the repository's [Security page](https://github.com/tranquocnhat94/openvision-rokid/security) if available. If that option is missing, open an issue asking for a private reporting channel. Keep technical details private until the maintainer responds.

Include the affected commit, component, impact and a minimal description using synthetic data. Never post credentials, logs, real endpoint names, screenshots of people, device identifiers, face vectors, contact records, audio or video. No response deadline is guaranteed.

## Protect research data

- Keep the service on loopback for development. Review the network, trust settings and access controls before using another machine. Deployment templates can listen on multiple interfaces. Avoid public exposure.
- Keep API keys on the backend in restricted files outside version control. Never put them on glasses or in browser code. Revoke or rotate an exposed credential promptly. Removing it from a file leaves earlier Git revisions intact.
- Obtain permission before recording or transmitting data. A conversation may use the microphone even while the camera is off. Cloud voice and optional visual verification can transfer data to external services.
- Use synthetic fixtures. Treat previews, exports, session traces and identity databases as private even after automated redaction. Review local retention and remove unnecessary copies.
