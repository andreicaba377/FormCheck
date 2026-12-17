# Privacy Policy – FormCheck

_Last updated: December 17, 2026_

FormCheck is an AI form coach: it watches your squats, deadlifts, push-ups and pull-ups through your camera, counts reps, scores each rep and flags form faults. This policy explains what data the app uses, where it goes and what is kept. It applies to the Anna App version of FormCheck and to the open-source web version in this repository.

## Summary

- **Your video never leaves your device.** Pose estimation runs locally in your browser.
- Only **workout results** (exercise, reps, scores, fault names, dates) are saved, so you can track your progress.
- The optional **AI Coach** sends those results, never video or images, to an AI model to write a coaching report. It runs only when you tap it, and shows the estimated cost first.
- There are **no ads, no analytics, no tracking cookies**, and no data is sold or shared for marketing.

## What data is used

| Data | Why | Where it is kept |
| --- | --- | --- |
| **Camera feed or a video you choose** | To detect your body position and count and score reps | Processed on your device only. Never uploaded or recorded by FormCheck. |
| **Workout results**: exercise, number of reps, per-rep scores, detected faults (e.g. "shallow depth"), date and time | To show your history, trends, streaks and personal bests | Anna App: in your Anna account (Anna app storage). Web version: in the `data/sessions.json` file of the server you run yourself. |
| **AI Coach request**: a summary of your workout results | To generate a personal coaching report when you open the AI Coach | Sent to the AI service provided by the Anna platform. Not stored by FormCheck. |

FormCheck does not ask for your name, email, location or contacts, and does not access your camera until you press "Start camera".

## Third parties

- **Anna platform (anna.partners):** hosts the Anna App, stores your workout results in your Anna account and provides the AI model used by the AI Coach. Anna's own terms and privacy policy apply.
- **Pose-detection models:** in the Anna App version, the models (MediaPipe and MoveNet) ship inside the app, so pose tracking works offline and makes no request to Google or any other third party. In the open-source web version, the MediaPipe model is downloaded from Google's model storage once, when you run `npm install`; if that download failed, the app loads it from Google's servers and the jsDelivr CDN when it starts. These are plain file downloads: no workout data or video is sent, but as with any web request the provider receives your IP address.

## Health information

Workout results can relate to your health and fitness. They are used only to show you your own progress and coaching. FormCheck's scores and AI Coach reports are **not medical advice**: if you feel pain or discomfort, stop and consult a qualified professional.

## Your choices

- Delete individual sets, or all of them with "Clear", in the History panel.
- Export your history as CSV at any time.
- Uninstall the app from Anna to stop using it; data in your Anna account is handled according to Anna's policies. In the web version, delete `data/sessions.json` on your server.

## Children

FormCheck is a general-audience fitness tool and is not directed at children under 13.

## Changes

If this policy changes, the updated version will be published at this address with a new "Last updated" date.

## Contact

Questions or requests about privacy: open an issue at https://github.com/andreicaba377/FormCheck/issues
