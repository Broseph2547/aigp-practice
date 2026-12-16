# AIGP Practice Bank

A single-page practice app for the IAPP Artificial Intelligence Governance Professional (AIGP) exam, built in the same style as the ISO/IEC 42001 Lead Auditor practice suite.

- 222 questions with an answer key checked against the AIGP Body of Knowledge v2.1 (effective 2 February 2026) and the law, framework or standard each question rests on
- 41 case-study questions and 12 choose-three questions (no partial credit)
- A full explanation for every question: why the answer is right, why each other option is wrong, the BoK domain, the source and a confidence rating, with notes on ambiguous or outdated questions
- Study mode (explanation after each question), Exam mode (results at the end) and Review mode (tap View answer to see the answer and explanation, with no timer and no scoring; it has its own no-repeat rotation, so back-to-back Review sessions cover every eligible question before repeating, and it leaves your scored history, results and rotation untouched)
- Default session matches the real exam: 100 questions, 165 minutes, weighted to the BoK v2.1 domain ranges
- Filter by domain or competency (I.A to IV.C) and by pool: not yet answered, missed last time, flagged, case study, choose three, low-confidence answers
- Smart no-repeat rotation per domain, with adaptive selection that favours questions you have missed or flagged
- Timer, question navigator, flags, resume a saved session, results by domain and question type, review missed or all, retake missed, print results
- A target score you set (the IAPP reports a scaled score, not a percentage)
- Installable on iPhone as a Home Screen app, with a fixed bottom navigation bar, and works offline after the first visit

## Files

- `index.html`: the app, with the question bank embedded
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png`: Home Screen app details
- `sw.js`: offline cache

## Publish on GitHub Pages

1. Create a new public repository, for example `aigp-practice`.
2. Extract this ZIP and upload every file to the root of the repository.
3. In the repository, open Settings, then Pages. Set the source to deploy from the `main` branch and the `/(root)` folder.
4. After a minute or two, open `https://<your-username>.github.io/aigp-practice/`.
5. On iPhone, open the link in Safari, tap Share, then Add to Home Screen.

After replacing files later, do one hard refresh (Command + Shift + R on macOS, Ctrl + Shift + R on Windows) or reopen the Home Screen app so the new cache loads.

## Data

Rotation, learning history, flags and results stay in the browser on each device. When the same page runs as a Claude artifact, progress is also saved to your Claude account so it follows you between devices.

Study material only. Not issued, endorsed or reviewed by the IAPP.
