# Scam Shield

Real-time detection of scam messages in Romanian, from WhatsApp notifications to a full-screen warning on the phone.

Built in one day by a team of three at the **R Systems side challenge, EESTEC LC Bucharest (19 November 2026)**.

**Detection:** Python · FastAPI · rule engine + fine-tuned Romanian BERT (PyTorch, Hugging Face Transformers)
**Mobile:** Java · Android (NotificationListenerService, VpnService, system overlay)
**Web:** single-page dashboard (HTML, CSS, JavaScript)

| Check a message | Batch dashboard | Scenario detail |
|---|---|---|
| ![Check a message](docs/screenshots/check-message.png) | ![Dashboard](docs/screenshots/dashboard.png) | ![Scenario detail](docs/screenshots/detail.png) |

---

## What it does

Scammers write to people on WhatsApp and SMS pretending to be a bank, a courier, the police or a relative in trouble. Scam Shield reads each incoming message, scores it against 13 red flags (code requests, impersonation, urgency, threats, payment requests, suspicious links and numbers, and more), and gives a verdict (**SCAM**, **SUSPICIOUS** or **SAFE**) with a short explanation in plain Romanian.

- **Whole conversations, not single messages:** the score is recomputed after every message, so the app also catches threads that build trust first and only ask for money or a code later. It reports the exact message where the first alarm appears.
- **Explainable:** every verdict lists the red flags it found, the message that triggered each one, and practical advice ("do not send the code, call the number on the back of your card").
- **On the phone:** the Android companion app watches WhatsApp notifications. When a message is a scam, it puts a full-screen warning over every app and cuts WhatsApp off the network until the user confirms they have read it.
- **Private by design:** everything runs locally. Message text is never stored or logged, not even in the web server's access log.

## How it works

```mermaid
flowchart LR
    WA[WhatsApp notification] --> NL[Android companion<br/>NotificationListenerService]
    NL -- "POST /api/analyze_text" --> API[FastAPI backend]
    WEB[Web app / dashboard] -- "/api/analyze, /api/batch" --> API
    API --> ENG[Detection engine]
    ENG --> R[Rules: 13 red flags,<br/>link and phone checks]
    ENG --> M[Fine-tuned Romanian BERT<br/>multi-label, calibrated thresholds]
    ENG --> V[Verdict, scam type,<br/>risk score, first alert]
    V --> NL
    NL --> OV[Full-screen overlay<br/>+ WhatsApp network block]
```

### Detection engine (`engine.py`, `model.py`)

- **Rules** detect each of the 13 red flags with normalised Romanian patterns (diacritics and casing removed). Links and phone numbers are checked against the official catalog: a look-alike domain or an unknown number claiming to be a bank counts as a suspicious contact.
- **Model:** a Romanian BERT fine-tuned for multi-label classification of the same 13 flags. It reads each message together with its preceding context. Each flag has its own threshold, calibrated on a held-out dev set (`model_out/thresholds.json`).
- **Combination:** final flags = rules **OR** model above threshold. Some flags (exact catalog lookups) are left to the rules only. Scoring uses the official point table, and the output is deterministic: the same input always gives the same result.

### Android companion (`AndroidStudioProj/`)

- `ScamNotificationListener` reads only WhatsApp notifications, and only after the user grants notification access. It filters out summary and status lines ("3 new messages", "backup in progress") and de-duplicates the notifications WhatsApp re-posts within seconds.
- `ScamShieldApiClient` sends the message to the backend off the main thread, falling back to the other usual port if nothing answers. Logs never contain message text.
- `ScamOverlay` draws a full-screen warning above all apps. Its button stays disabled for 15 seconds before the user can dismiss it, so the warning is actually read.
- `WhatsAppBlockVpnService` cuts **only** WhatsApp off the network with a local VPN that drops its packets. Other apps are untouched, and nothing is forwarded or inspected.

### WhatsApp-style simulator (`Whatsapp/`)

A small Android app that replays test scenarios as a live chat, posting real notifications one message at a time. It drives the whole pipeline end to end during demos without involving real WhatsApp accounts.

## Results

Measured with `evaluate.py`, which scores verdict, scam type, first-alert position and red flags against an answer key:

| Data set | Rules only | Rules + model |
|---|---|---|
| Official validation set (15 scenarios) | 63 / 63 | 63 / 63 |
| Team's unseen test scenarios (7 scenarios) | 38 / 41 | 39 / 41 |

The validation set was available while the rules were written, so the unseen test scenarios are the more honest measure. They were written by hand, kept out of training, and their expected answers were decided before running the detector.

## Running it

### Backend and web app

Requirements: Python 3.10+ and [Git LFS](https://git-lfs.com/) for the model weights (about 500 MB).

```bash
git lfs pull                     # downloads model_out/model.safetensors
pip install -r requirements.txt

python app.py                    # rules + model, http://localhost:8000
python app.py --no-model         # rules only, starts instantly
```

The server listens on all interfaces, so a phone on the same Wi-Fi can reach it at `http://<laptop-ip>:8000`.

### Evaluation

```bash
python evaluate.py data/validation_set data/validation_expected_results.csv
python evaluate.py data/my_tests data/my_tests_expected.csv --no-model
```

### Android apps

1. Open `AndroidStudioProj/` (companion) and, optionally, `Whatsapp/` (simulator) in Android Studio and run them on a device or emulator (Android 7.0+).
2. In the companion app, set the backend URL. The default, `http://10.0.2.2:8002`, reaches the host machine from the emulator, and the app also tries port 8000. On a real phone, use the laptop's LAN IP.
3. Grant **notification access**, **display over other apps** and the one-time **VPN** consent when the app asks.
4. Use the built-in demo button, or play a scenario in the simulator, and watch the warning appear.

## Project structure

```
├── engine.py            detection engine: rules, scoring, verdicts, first alert
├── model.py             BERT inference, shared input format
├── train.py             fine-tuning + per-flag threshold calibration
├── gen_data.py          synthetic Romanian training data
├── evaluate.py          scores a folder of scenarios against an answer key
├── warnings_ro.py       user-facing warnings (Romanian / English)
├── app.py               FastAPI server (web app + API)
├── static/index.html    web app: single check, dashboard, read-aloud, CSV export
├── model_out/           fine-tuned model, tokenizer, thresholds, dev report
├── data/                official catalog, validation set, team test scenarios
├── AndroidStudioProj/   Android companion app
└── Whatsapp/            Android chat simulator for demos
```

## Team

| | Main contributions |
|---|---|
| **Andrei Neagu** ([@NeaguAndrei23](https://github.com/NeaguAndrei23)) | Model training and calibration, synthetic data, detection rules, evaluation |
| **David**(https://github.com/LitescuDavidAdrian) | Web app and dashboard, user-facing warnings |
| **Daniel Harton** ([@danielharton](https://github.com/danielharton)) | Android companion app (notification listener, overlay, WhatsApp network block, backend client), chat simulator, test scenarios |
