# WebSDK repository layout

[Русский](repository-layout.md) · **English**

| Directory | Purpose |
| --- | --- |
| `agil/websdk` | The call widget, JavaScript SDK, Web Component, and example pages |
| `agil/core/packages/protocol` | Shared configuration, event, and message schemas for the client and server |
| `agil/core/apps/dashboard` | Documentation rendering files used by the demo build |

These paths match the source project so the WebSDK can build independently with the same imports. The server application lives in [agilframe-core](https://github.com/GillHD/agilframe-core). [Source revision for the shared components](https://github.com/GillHD/agilframe-core/commit/e49af79496ed8d4e200f520e2f7dd162bf789a7d)

Project guides live in `docs/`. The root holds the README, license, contribution and security policies, and build files.
