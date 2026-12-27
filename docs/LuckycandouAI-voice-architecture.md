# LuckycandouAI voice integration plan

This document records the integration contract for the Note9 voice companion. It is an implementation plan, not a claim that voice control is already present.

## Target device

- Samsung Galaxy Note9 (SM-N9600), Android 10 / One UI 2.5.
- Keep the existing Android application ID and namespace `net.oxog.phonebox.deskpanel`; changing either would break upgrade identity and stored app data.
- Keep the existing paired-computer identity, certificate pinning, and request token. Do not create a second unauthenticated network path.

## Existing desktop-agent contract

The PhoneBox agent already exposes:

- `GET /api/config`: returns a public, phone-safe configuration object. The agent creates it through `Config.ToPublic(...)`; shortcut command lines and other private settings must not be exposed to the voice feature.
- `POST /api/run/{id}`: runs a configured shortcut by its stable ID. The phone must send only the ID, never a command line, executable path, shell text, or arguments.
- `GET /api/state`: live state and toggle information.

The Android `AgentLink` already owns USB/Wi-Fi routing, pairing tokens, and TLS certificate pinning. Voice-control requests must reuse this link and its existing authorization. The voice feature should parse the public shortcut list from `/api/config`, refresh it when the config version changes, and match recognized phrases to configured shortcut labels/IDs. It must not hard-code a list of Windows applications.

## Voice service design

Implement a separate Android foreground service rather than coupling microphone capture to the panel Activity or clipboard service.

Required service states:

1. `STOPPED`
2. `STARTING`
3. `WAITING_WAKE_WORD` — UI status: `等待唤醒词：蚕豆`
4. `LISTENING_COMMAND`
5. `PROCESSING`
6. `SPEAKING`
7. `RECOVERING`

Every completed, failed, timed-out, or cancelled command must release the current recognizer/audio resources and return to `WAITING_WAKE_WORD` unless the user explicitly paused the service. Prevent overlapping microphone owners and make cleanup idempotent. A service restart must not leave the state stuck at the command-listening prompt.

## Android 10 lifecycle requirements

- Declare `RECORD_AUDIO`, `FOREGROUND_SERVICE`, and a microphone foreground-service type on the service.
- Start foreground notification immediately when the service starts.
- Request microphone permission from a visible Activity before enabling voice standby.
- Add a boot receiver for `BOOT_COMPLETED`; only restore standby when the user previously enabled it and microphone permission is still granted.
- Provide an explicit pause/stop action in the notification and app settings.
- Document Samsung battery optimization / background-running settings.
- Treat force-stop, permission revocation, and OEM task killing as recoverable conditions; do not promise that Android can restart a force-stopped app.
- Keep Android 13+ notification permission and Android 14+ foreground-service restrictions guarded by SDK checks because the project targets a newer SDK while supporting older phones.

## Local inference pipeline

Keep the initial Note9 pipeline modular so each component can be measured independently:

- Wake-word detector: local, always-on, low-cost keyword spotting for `蚕豆`.
- ASR: offline Mandarin speech recognition.
- Intent router: deterministic command classification first; a small local language model may normalize phrasing but cannot directly execute arbitrary code.
- TTS: local Mandarin neural female voice, with latency and memory measured on the Snapdragon device before selecting a model.

Record wake-word false accepts/misses, command recognition, inference duration, audio underruns, and memory use without storing raw microphone audio by default.

## Device actions

- Flashlight: use Android `CameraManager.setTorchMode`, check camera/flash availability, and handle camera-in-use and permission errors.
- Computer shortcut: send the configured shortcut ID through the paired `AgentLink` to `POST /api/run/{id}`.
- Computer shutdown: do not implement as a normal shortcut or free-form shell command. Add a narrowly scoped desktop-agent operation with a short-lived confirmation token. The first phrase (e.g. “关闭电脑”) only creates a pending request; “确认关机” consumes the pending token once; “取消关机” clears it. Expire the request automatically and reject stale/replayed confirmations.

## Acceptance tests

- First wake and at least 20 consecutive wake/response cycles without manually toggling the service.
- Return to `等待唤醒词：蚕豆` after success, no-speech timeout, ASR failure, TTS completion, network failure, and cancellation.
- Quiet and mixed-noise tests at several distances, with false-accept checks.
- Screen off, reboot, permission revoked, battery optimization enabled/disabled, and force-stop behavior.
- Flashlight on/off and unavailable-flash behavior.
- Every configured shortcut appears in the voice command catalogue; deleting or renaming a shortcut is reflected after config refresh.
- Shortcut execution uses only an ID and remains protected by the existing paired link.
- Shutdown cannot happen from the first phrase, cannot be triggered by a model-generated shell string, and cannot be replayed after confirmation.
