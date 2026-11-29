# Contractor demo redesigns (v7)

Five static one-page demo redesigns, remade from Puchku's v6 builds. Each folder is a self-contained site: `index.html` plus `img/`. There's no build step.

| Folder | Business | v6 preview |
|---|---|---|
| `ecoheat/` | Ecoheat | https://p-z86lnapijnddwmfq.vercel.app/ |
| `cleanpro/` | HVAC CleanPro | https://p-3uubqp0w7ep3sb5e.vercel.app/ |
| `macsiair/` | MACSiAIR | https://p-6x4x24kqo9unc0z1.vercel.app/ |
| `jmr/` | JMR Plumbing | https://p-abi6p6saovu0mp86.vercel.app/ |
| `ajw/` | AJW Mechanical | https://p-kmtbvhix7eo2kdph.vercel.app/ |

## What changed from v6

All five v6 sites used one template: a blurred photo hero, a product cutout on a 3D pedestal, glowing pill buttons, a caps eyebrow label, a three-stat row and "Step 01 ·" cards. v7 drops that shared template and gives each business its own layout, type and colour, built from its own trade and facts:

- **Ecoheat**: the $39/$75 offer as a printed rate card, and rebates as a dated ledger with a status for each program. Every fact and wording fix from v6 is kept.
- **HVAC CleanPro**: all type and no photos (still none of theirs are used). It's built around a "signs it's time to call" list taken from their own copy.
- **MACSiAIR**: dark, in their lime, with the duct clean shown as a written job report (their own differentiator) and a grid of their real photos. The mascot moves out of the hero.
- **JMR Plumbing**: owner-led. Jordan's photo and a 24/7 call-or-text panel lead, and the service towns run as a route from St. Stephen.
- **AJW Mechanical**: an established firm since 1996. Unblurred crew photo, separate residential and commercial sections, the team with real faces, and the address and toll-free number up top.

Each site keeps all of v6's facts, its "Demo redesign preview. Not affiliated" footer, its sources note and its demo-only quote form.

## Deploy

From inside a site folder, either of these works:

    npx vercel deploy --prod

Or drag the folder into https://vercel.com/new.
