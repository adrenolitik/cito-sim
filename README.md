# Emergency Surgical Disease Simulation

[![Site](https://img.shields.io/badge/site-adrenolitik.github.io%2Fcito--sim-e0694f)](https://adrenolitik.github.io/cito-sim/) [![GitHub Pages](https://img.shields.io/website?url=https%3A%2F%2Fadrenolitik.github.io%2Fcito-sim%2F&label=pages&up_message=online&down_message=offline&color=e0694f)](https://adrenolitik.github.io/cito-sim/) [![License: MIT](https://img.shields.io/github/license/adrenolitik/cito-sim?label=license&color=e0694f)](LICENSE)

A separate version of the “One Diagnosis” project about ten emergency surgical diseases. One self-contained `index.html`: no build step, no dependencies, no network. It follows the structure of the main project, [odin-diagnoz](https://github.com/adrenolitik/odin-diagnoz).

The interface is bilingual: on the first visit the language is chosen from the browser; the **RU / EN** switch in the top right corner overrides it and the choice is saved. Russian description: [README.ru.md](README.ru.md).

**Site:** https://adrenolitik.github.io/cito-sim/
**Repository:** https://github.com/adrenolitik/cito-sim

## What it is

A simulation of one acute episode. The disease is drawn by statistics (or chosen by hand), and so are sex, age and country. Time runs in hours: from first symptoms to the emergency room, tests, surgery, the first day after and recovery. Time stops in five places, and every decision changes the odds.

There are ten diseases in the simulation:

1. acute appendicitis;
2. acute cholecystitis;
3. acute pancreatitis;
4. perforated peptic ulcer;
5. bleeding peptic ulcer;
6. strangulated hernia;
7. acute intestinal obstruction;
8. acute diverticulitis;
9. acute mesenteric ischaemia;
10. abdominal trauma.

## Running it

Open `index.html` in a browser. A local server is optional; if you need one:

```bash
python -m http.server 8000
```

then open `http://localhost:8000/`.

## The five pauses

1. **First symptoms** — call an ambulance, wait until morning, or take a painkiller and go to bed.
2. **The emergency room** — a full work-up (tests, ultrasound or CT), the surgeon’s examination only, or go home.
3. **The treatment decision** — depends on the disease: a full procedure, a compromise, or refusal. For pancreatitis this is intensive care; for a bleeding ulcer it is endoscopic haemostasis.
4. **The first day after** — stay under observation, pay for a private room, or discharge yourself early.
5. **Recovery** — diet and a follow-up visit, private rehabilitation, or an early return to work.

## What is modelled

- ten diseases: frequency, sex, age, the “window” before severe complications;
- delay until the ambulance, tests, waiting for the operating theatre (depends on access to care), time to treatment;
- growth of severity, risk of death before and after the procedure (depends on time, access, age and the extent of the operation);
- complications and late consequences, money (personal costs grow with the country’s `oop`);
- spontaneous resolution after refusing treatment — in some diseases;
- four neighbouring lives in other countries with the same diagnosis;
- an end card with the outcome, the decisions made and the facts.

The country setting changes the speed of care and the availability of a theatre, intensive care and scans. It is not decoration: in the model, low access ends in death or severe consequences noticeably more often.

## Data

- GBD 2019 — appendicitis and pancreatitis incidence, injury deaths;
- WSES / EAES guidelines — acute appendicitis, cholecystitis, diverticulitis, obstruction, strangulated hernia;
- Tokyo Guidelines — acute cholecystitis;
- Atlanta Classification / IAP-APA — acute pancreatitis;
- ATLS — abdominal trauma;
- reviews on acute mesenteric ischaemia and upper gastrointestinal bleeding.

The figures are rounded and intended as a guide, not as medical advice.

## Limitations

This is a model, not a forecast. It does not account for comorbidities, pregnancy, paediatric specifics, real bed availability or regional treatment costs; it simplifies the likelihood of complications and the speed of progression. The horizon is one acute episode, not a whole life.

The simulation is educational: it does not diagnose, prescribe treatment or replace a doctor. For real abdominal pain, call an ambulance.

## Controls

- `1`–`3` — choose an answer at a pause;
- `space` — pause;
- `Esc` — leave the simulation;
- settings, language and lived cases are stored only in the browser (`es.settings.v1`, `es.lang.v1`, `es.lives.v1`).

## Licence

MIT, as with the main project.
