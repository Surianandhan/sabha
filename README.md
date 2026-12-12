# Sabha: put your hardest decision before a council

**Hackday Dec 2026 · Team TrishulX · built fresh on 12 December 2026**

Sabha is an AI decision council. You describe a hard choice. Claude convenes **four advisors built for your exact situation** (for example *The Placement Officer*, *The Family Accountant*, *You at 30* and a *Contrarian*). Then they:

1. **Convene**: Claude reads your dilemma, names the real options and picks advisors whose views will clash in useful ways.
2. **Opening round**: each advisor takes a side and makes one concrete argument from their point of view.
3. **Rebuttal round**: each advisor challenges another by name, concedes a fair point and may change their mind.
4. **Interrupt**: you can add facts or push back mid-debate, and the council responds.
5. **Vote**: each advisor votes in character, with a confidence score and a one-line reason.
6. **Verdict**: a chair judges on the merits rather than just counting votes. The verdict covers the choice, reasons, risks with fixes, *what would flip the decision*, and three dated next steps. You can copy it with one click.

## Why

One AI answer to a big decision is a single opinion. Real decisions get better when different views collide. Sabha makes those views argue, keeps a transcript, and leaves the final call with you.

## How it's built

- One `index.html` with no build step and no framework. The page is about 20 KB.
- The live AI runs through Claude's artifact runtime (`claude.use("sample")`), so there are **no API keys** in the code. Each viewer's calls go through their own Claude session.
- Every stage is its own Claude call: 1 convene + 4 openings + 4 rebuttals + 1 vote + 1 verdict = **11 calls per debate**. Each later prompt includes the transcript so far, so advisors really respond to each other.
- Structured stages (convene, votes, verdict) return JSON, and the page validates it before drawing anything.
- **Demo replay mode** plays a full recorded debate, so the experience works even where live AI isn't available.
- The council chamber is drawn as live SVG: the current speaker's seat pulses and the spokes light up as votes come in. A progress line tracks the five stages. The page supports light and dark themes, works on phones, honours reduced motion, and escapes all model output before showing it.

## Run it

- **Live:** open https://claude.ai/artifact/Kzsy1Mutn3H6SNDiDS95hj and press *Convene the council*.
- **Locally:** open `index.html` in a browser and press *Watch a demo debate*. Live mode needs the Claude runtime.

## Credits

Built by Surianandhan Sridhar (solo team) for Hackday Dec 2026, with Claude as the AI engine.
