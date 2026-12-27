# Clinic Line

A voice-first appointment desk for a clinic. An agent answers a simulated call, asks for the language (English, Hindi or Marathi), takes the patient's name, age and problem, picks a department and doctor, issues a token and adds the patient to that doctor's live queue.

## Run it

    python3 -m http.server 8000

Then open http://localhost:8000 in Chrome. Voice input uses the browser's speech recognition; you can also type.

## How it works

- Single HTML file, no build step
- Web Speech API for listening and speaking
- Keyword rules pick the department; when hosted as a Claude artifact, Claude also helps
- Emergency signs skip booking and tell the caller to ring 108 or 112
- Standalone, bookings are saved in the browser's local storage

## Limits

This is a demo. The doctors are fictional, it does not diagnose, and it is not a real phone line. Do not enter real patient data.

## Next steps

- Real phone calls through Twilio or Exotel
- A backend and database shared between devices
- Staff login
