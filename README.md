# LungPath

An interactive lung cancer education and navigation app. One file, `index.html`, no build step.

## Run it

Sign-in uses browser encryption, which needs `https://` or `localhost`:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open http://127.0.0.1:8000

## What is live, local, or still to do

| Part | Status |
| --- | --- |
| Profile, journey map, 9 modules, badges, companion tools | Working |
| Clinical trials | Live from the ClinicalTrials.gov v2 API. ZIP lookup by Zippopotam.us |
| Stories | Links to 8 real stories on the LCRF and GO2 websites. Descriptions are ours |
| Population figures | SEER (US) and WHO, typed in by hand. Update yearly in `PAGES.people` |
| Sign-in | Passphrase, encrypted on one device (PBKDF2 + AES-GCM). No server account, recovery or sync |
| Member counts | Not built. Needs a server, opt-in consent, and hiding of small groups |
| Clinical review | **Not done.** Lessons are drafted general knowledge, not checked line by line against the listed sources. Oncology professionals must review the content before patients use it |

## Before real patients use it

1. Clinician review. Medical text is in the content constants at the top of the script, plus `MODULES`, `CUSTOM.branch`, `VIZ` captions, `symptomFlag` and `STAGE_RE`/`geneRole` (trial tags).
2. Privacy and legal review (HIPAA, state health-data laws, consent wording).
3. A real backend if accounts must work across devices or members should be counted.
4. Permission from LCRF and GO2 for how their stories are featured.
5. Testing with patients, and an accessibility audit.
6. Self-host the fonts, Three.js and the 3D model, so no outside service sees visitors.

## Credits

3D lungs: Z-Anatomy / BodyParts3D via anatomy-yoga-model, CC BY-SA 4.0, recolored.
The earlier version is in `archive/lungpath-profile-v2.html`.
