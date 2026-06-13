# ExamGuard — exam integrity without surveillance

**Theme: Examinations · FAR AWAY 2026**

Online exam proctoring today means streaming a student's webcam to a company's
servers. It's invasive, expensive, and a privacy liability. **ExamGuard flips the
model: all AI runs inside the student's own browser. No video, no audio, and no
biometrics ever leave the device.** The only thing the system produces is a small,
cryptographically tamper-evident log of integrity *events* — which a school can
trust without ever watching a single frame.

> One sentence for the judges: *We make exam integrity possible without putting
> students under surveillance.*

---

## What it does (live, in real time)

- **478-point face mesh** runs on-device (Google MediaPipe FaceLandmarker, WASM/GPU).
- **Multiple-person detection** — flags when more than one face enters frame.
- **Absence detection** — flags when the candidate leaves.
- **Gaze-off-screen detection** — estimates eye direction from iris geometry
  (no extra model) and flags sustained looking-away.
- **Window-focus detection** — catches tab/app switching, the classic cheat tell.
- **Fused risk score (0–100)** — signals are weighted and time-smoothed into one
  live integrity reading: *clear → watch → alert*.
- **Tamper-evident event log** — every event is chained with a **SHA-256 hash of
  the previous event**, so the exported report can be independently verified and
  cannot be silently edited after the fact.

## Why this can win

| Judging criterion | How ExamGuard answers it |
|---|---|
| Technical depth | Real-time ML inference pipeline + iris-geometry gaze estimation + cryptographic hash chain. Not an API wrapper. |
| Real-world impact | Solves a genuine, current tension: integrity vs. student privacy. |
| Scalability | Inference is on-device → server cost is ~zero per exam. Scales to millions. |
| Engineering quality | Single deployable static app, debounced signal state machine, verifiable log. |
| Design & UX | Instrument-panel console, live telemetry, honest privacy framing. |
| Execution | It actually runs and ships to a live URL. |

---

## Run it locally

The camera and crypto APIs require a secure context (`https://` **or** `localhost`).

```bash
# any static server works — pick one:
npx serve .
# or
python3 -m http.server 8000
```

Open `http://localhost:8000`, click **Start session**, allow the camera.

## Deploy a live URL (for the optional submission field)

The whole app is one static file. Easiest paths:

- **Vercel:** `npm i -g vercel && vercel` (point it at this folder)
- **Netlify:** drag the folder onto app.netlify.com/drop
- **GitHub Pages:** push to a repo, enable Pages on the `main` branch root

Any of these gives you an `https://` URL where the camera works.

---

## How it works (architecture)

```
camera (getUserMedia)
        │  frames never leave the browser
        ▼
MediaPipe FaceLandmarker  ──►  478 landmarks × up to 4 faces  (WASM + GPU)
        │
        ├─ face count        ──► absence / multi-person signals
        ├─ iris vs eye-corner ──► gaze-offset estimate
        └─ (visibilitychange) ──► window-focus signal
        ▼
debounced signal state machine  (a signal must persist ~0.5s before it logs)
        ▼
   ┌────────────────────────┬───────────────────────────┐
   ▼                        ▼                           ▼
risk fusion (EMA-smoothed)  live telemetry         SHA-256 hash chain
   ▼                                                    ▼
integrity score 0–100                        tamper-evident event log
                                                        ▼
                                          downloadable, verifiable report.json
```

**Gaze estimate (the interesting bit):** for each eye we take the iris centre and
the two eye-corner landmarks, then compute where the iris sits between them
(≈0.5 = centred). Average both eyes; a large deviation means the candidate is
looking off to the side. This needs *no second neural network* — it's geometry on
landmarks we already have, which keeps it fast and fully on-device.

**Hash chain (the trust bit):** `hash(n) = SHA-256(hash(n-1) + event(n))`. Change
any past event and every following hash breaks — the **Verify chain** button
proves the log is intact. That's what lets a school trust the report without the
video.

---

## Roadmap (say this when judges ask "what's next")

- Phone/object-in-frame detection (object-detection model, still on-device)
- Audio anomaly detection (second-voice) via on-device VAD
- Per-exam policy config + LMS (Moodle/Canvas) plugin
- Signed reports (institution public key) for legal-grade integrity

---

## Defending it to judges (read this before Round 2)

The rules say judges check commit history and may ask you to explain the code.
Be ready to answer, in your own words:

1. *Where does the AI actually run?* In the browser, via MediaPipe WASM — open
   DevTools → Network and show no video is uploaded.
2. *How is the gaze detected?* Iris position between the eye corners (show the
   `gazeOffset` function).
3. *Why is the log trustworthy?* The SHA-256 chain — demo the Verify button, then
   hand-edit one event in the exported JSON and show it breaking.
4. *Why does this matter?* Privacy-preserving proctoring is a real, unsolved
   tension. Name it.

Commit in stages as you build (camera → detection → signals → risk → hash chain),
not one giant commit. That history *is* part of your score.

---

## Tech

Vanilla HTML/CSS/JS · MediaPipe Tasks Vision (FaceLandmarker) · Web Crypto
(SHA-256) · zero backend. ~1 file, deploys anywhere.
