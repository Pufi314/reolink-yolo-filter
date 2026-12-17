# Project status

| Feature | PRD | Status |
|---------|-----|--------|
| Reolink email security filter | [001](001-reolink-email-security-filter.md) | implementation |

## Phase 2

- Behaviors done: combined person/animal forwarding, camera-name subjects with original-subject fallback, per-camera confidence overrides, multiple recipients, camera-folder timestamped archive of qualifying images, false-trigger discard, environment validation, retry handling, Compose and Synology setup documentation.
- In progress: Docker build/runtime verification (Docker is unavailable in the current environment).
- Not started: user end-to-end run on Synology.
- Assumptions: authenticated SMTP with STARTTLS; all animal images are evaluated; camera names are matched case-insensitively as whole words; unspecified camera thresholds use the global threshold; every configured recipient receives all forwarded alerts; qualifying images are archived before SMTP delivery in a per-camera folder using UTC email timestamps; no automatic deletion.
- Next action: build and run the container on a Docker host, then exercise each alert outcome against the configured mail services.
