# Clinic Line

A voice-first appointment desk for a clinic. An agent answers a simulated call, asks for the language (English, Hindi or Marathi), takes the patient's name, age and problem, picks a department and doctor, issues a token and adds the patient to that doctor's live queue.

## Run it

    python3 -m http.server 8000

Then open http://localhost:8000 in Chrome. Voice input uses the browser's speech recognition; you can also type.

## Features

- Five-step intake (language, name, age, problem, confirm) with live extracted details
- Real microphone input (Web Speech API) with typing as fallback, plus a scripted demo call in all three languages
- Post-call summary with read-aloud and copy
- Queue board with metrics, search, filters, call / in-cabin / done / no-show and CSV export
- Keyword rules pick department and priority; when hosted as a Claude artifact, Claude also helps
- Emergency signs tell the caller to ring 108 or 112 and go to the top of the queue
- Standalone, bookings are saved in the browser's local storage
- Single HTML file, no build step

## Limits

This is a demo. The doctors are fictional, it does not diagnose, and it is not a real phone line. Do not enter real patient data.

## Next steps

- Real phone calls through Twilio or Exotel
- A backend and database shared between devices
- Staff login
