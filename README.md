# Step-up check for the residence entrance

![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![license](https://img.shields.io/badge/license-MIT-green)

## What's new

**0.1.0** — first cut

- Readable risk rules in plain Kotlin
- State machine: idle, need face, checking, cleared, blocked
- A match for someone else is a block
- Works with any sign-in you already have

**Unreleased** — planned

- Load rules from a JSON file so they can change without a release
- Add a velocity rule (too many events per hour)
- Log rule hits for tuning
- Unit tests for each rule

## About

Asks a resident for a face check only when a risk rule fires, so most sessions are never interrupted. Opens a residence hall door for enrolled students and logs who came in.

Face matching and liveness come from the FaceOnLive Android SDK, so the images never leave the phone: [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).

## Getting started

- [ ] `app/libs/` needs the FaceOnLive aar; it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android.
- [ ] Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`).
- [ ] Android Studio Hedgehog or newer with JDK 17. Open the project and wait for the sync.
- [ ] Plug in an arm64 phone and run the `app` configuration.
- [ ] Press the two buttons: a small action clears at once, the big one from a new device asks for a face check.

## Links

Part of a bigger KYC flow? There is a server-side agent for the whole thing: [FaceOnLive/idv-agent](https://github.com/faceonlive/idv-agent).
