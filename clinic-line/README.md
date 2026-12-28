# 📞 Clinic Line

**A voice-first appointment desk for clinics, in English, Hindi and Marathi.**

A patient "calls", the desk asks for their language, name, age and problem, issues a token and puts them in the doctor's queue. Built as a single HTML file with no framework and no build step.

![Call console with post-call summary](screenshots/call.png)

## Why

In a busy OPD, someone has to answer the phone, write down details and keep the queue in order. This demo shows how a voice agent could take that first step, including for callers who are more comfortable in Hindi or Marathi than in English.

## Features

**Call console**
- Five-step intake: Language → Name → Age → Problem → Confirm
- Speech input and spoken replies, with typing as a fallback
- Scripted demo call in all three languages
- Live transcript and extracted details
- Post-call summary with read-aloud and copy

**Queue board**
- Metrics: waiting, average wait, emergency/priority, completed today
- Search and filters
- Call next, mark in-cabin, done and no-show
- CSV export of the day's queue

![Queue board](screenshots/queue-board.png)

## Try it

```bash
git clone https://github.com/bhardwajpatil/codes.git
cd codes/clinic-line
python3 -m http.server 8000
```

Open <http://localhost:8000> in Chrome and click **Simulate Demo Call**. To speak instead, click **Start new call**, then **Mic**, and allow the microphone.

## How it works

```mermaid
flowchart LR
    A[Caller speaks or types] --> B[Language, name, age, problem]
    B --> C{Emergency signs?}
    C -- yes --> D[Say: call 108 or 112<br>Top of the queue]
    C -- no --> E[Confirm details]
    E --> F[Pick department and priority]
    F --> G[Token and queue board]
    D --> G
```

| Part | Used |
|---|---|
| Interface | HTML, CSS, vanilla JavaScript |
| Speech | Web Speech API (recognition and synthesis) |
| Department and priority | Keyword rules in three languages. The Claude artifact version can also ask Claude |
| Storage | `localStorage` (shared database in the artifact version) |

## Limits

- A demo, **not a medical device**. It does not diagnose.
- Doctors and patients shown are fictional. Do not enter real patient data.
- Not connected to a phone network.
- Speech support and voices vary by browser and device.
- Keyword matching can miss or misread symptoms.

## Roadmap

- [ ] Real phone calls through Twilio or Exotel
- [ ] Backend and shared database
- [ ] Staff login
- [ ] SMS token confirmation
- [ ] Test suite for the triage rules

Built with help from Claude.
