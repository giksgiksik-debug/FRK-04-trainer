# FRK.04 Trainer

Mobile-first React/Vite simulator for practical FRK.04 exam tasks. No login or backend is required.

## Exam catalogue

The app contains 15 complete practice cards:

- **1 reference card (June 2024):** manicure biologiczny + paraffin hand care. Its R.1–R.6 assessment criteria and accepted answers are transcribed from the user-provided `FRK.04-01-24.06-SG` `Zasady oceniania` file (36 criteria).
- **10 archive-topic reconstructions (2021–2026):** facial care, sonophoresis, feet care, pregnancy-aware facial massage, cartridge waxing, anti-cellulite ultrasound/body wrapping, biological pedicure, apparatus facial care, microdermabrasion/sonophoresis, and Chinese cupping massage.
- **4 additional FRK.04 learning modules:** vascular skin care, cavitation + darsonvalization, and brow/eyelash styling.

The 14 archive/module cards are clearly labelled as **training reconstructions**, not official CKE keys. The detailed official assessment keys for those sessions were not present in the accessible source files. Each reconstruction has an authored 18-criterion rubric distributed across R.1–R.6. It must not be represented as the exact CKE marking scheme.

## Exam flow

1. Choose a complete client scenario.
2. Read the brief and the task objective.
3. Work through R.1–R.6 in order, choosing one or multiple actions as instructed.
4. Review or change answers before submission.
5. Submit the whole card to receive the score, correct answers, and explanations of errors.

A 120-minute timer can be disabled. Attempt history is stored locally in the browser. The June 2024 reference card is scored out of 36; its 27/36 threshold corresponds to the provided key context. The reconstructed cards use a clearly labelled training threshold of 75%, not an asserted official CKE pass score.

## Run

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Source and provenance

- User-provided scoring key: `FRK.04-01-24.06-SG`, `frk4_cz24_klucz1.pdf`.
- User-provided analytical archive: `Аналитика и ключи CKE — FRK.04 (Январь 2027).md`.
- Other session topics are based on the archive summaries. Where a matching official `Zasady oceniania` key was not available, answer options and explanations are authored training content.

## Important

Contraindications, exposure times, device parameters, and product compatibility must be checked against the actual exam scenario and the specific manufacturer's instructions. This is an independent learning project, not an official CKE product.


## Source layout

The application source is maintained as editable files in `src/` (`main.jsx`, `style.css`) with Vite configuration at the repository root. The legacy ZIP is retained only as a migration backup.
