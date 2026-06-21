<div align="center">

# 🌱 CarbonLens
### *Know your footprint. Make it real — not overwhelming.*

![Built with Google Antigravity](https://img.shields.io/badge/Built%20with-Google%20Antigravity-4285F4?style=for-the-badge&logo=google&logoColor=white)
[![Hack2skill PromptWars](https://img.shields.io/badge/Hack2skill-PromptWars%20Virtual%20%7C%20Challenge%203-FF6B35?style=for-the-badge)](https://hack2skill.com/event/pwvirtual1)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

**[🚀 Live App](https://carbonlens-hackathon.netlify.app) &nbsp;·&nbsp; [📝 Technical Blog](https://carbonlens.hashnode.dev) &nbsp;·&nbsp; [💼 LinkedIn Post](YOUR_LINKEDIN_URL_HERE)**

</div>

---

![CarbonLens Dashboard](./assets/screenshot.png)

---

## What is CarbonLens?

Most carbon trackers fail because they demand precision users don't have — gram-level food logging, per-person electricity splits, commute guilt. People open them once and never return.

CarbonLens is built on one principle: **ask only what you actually know.** Every estimate shows a confidence level that improves as real data accumulates. The number earns your trust — it doesn't demand it upfront.

---

## ⚡ Built with Google Antigravity

This project was built entirely through **intent-driven development** — prompting at the product design level, not the code level.

| Instead of... | I prompted... |
|---|---|
| Writing component logic | *"Build a food logger where users tap a category, not a quantity. Unknown foods get a fallback: ruminant? cattle-sized or goat-sized? That distinction is real — 55 vs 25 kg CO₂e/kg."* |
| Wiring state manually | *"Rolling 7-day average using same-weekday priors, not sequential backfill. Each component fills gaps independently."* |
| Coding suggestion logic | *"Daily suggestions must be same-purpose swaps only — never 'eat less'. Red meat → chicken/eggs. Rice → millets. Petrol → CNG/EV. Show the kg CO₂e saved."* |
| Building household flows | *"Cook logs quantity + member shares. Eater logs waste. Roles flexible per meal. Waste data strictly private — never shown as comparison between members."* |

> Antigravity compressed a week of design + development into a single day by shifting the bottleneck from *writing code* to *making the right product decisions*.

---

## 🏗️ How It Works

```
CarbonLens
├── ⚡ Quick Check    — No signup · instant estimate · 7-day grace to convert
├── 📊 Start Tracking — Persistent logs · rolling averages · week-on-week trends
│
├── 🍽️  Food          — Tap categories (not grams) · household mode · private waste data
├── 🚗  Travel        — Mode + km only · non-commute · fuel type saved once
├── ⚡  Electricity   — Single monthly bill · India grid (~0.7 kg/kWh) · never per-person
│
├── 🔄  Rolling Avg   — 7-day same-weekday backfill · per-component independence · live confidence score
└── 💡  Suggestions   — Swap-based nudges vs same weekday last week · rotating awareness tips
```

---

## 🎯 Key Design Decisions

**Food: categories beat grams.** The emissions gap between beef (~55 kg CO₂e/kg) and vegetables (~0.4 kg) is 100×. That gap is *between* categories, not within them. A confident category tap is better data than a guessed gram-weight.

**Travel: distance only, commute excluded.** Per-km factors already encode real-world driving conditions. Commuting is a structural constraint, not a daily choice — showing it daily is guilt without agency.

**Electricity: the bill is the bill.** One monthly entry for the whole household. Splitting per-person systematically penalizes whoever is home most — almost always a caregiver. The bill is the bill.

**Indian EVs: not zero.** India's grid is ~60–70% coal. EVs produce ~30–40% lower lifecycle emissions than petrol — real, but not zero. CarbonLens shows the honest number.

**Water: excluded on purpose.** Its direct footprint is already inside your electricity bill. Its large embedded number (agriculture) is already inside food emission factors. Tracking it separately double-counts both.

---

## 📚 Data Sources

All emission factors are hardcoded peer-reviewed constants — no live dataset, no hallucinated numbers.

| Category | Source |
|---|---|
| Food emission factors | Poore & Nemecek (2018), *Science* — 38,700 farms, 119 countries · [OWID](https://ourworldindata.org/food-choice-vs-eating-local) |
| Ruminant methane (cattle vs. goat) | IPCC (2019) Guidelines, Vol. 4: Agriculture & Land Use |
| India grid factor (~0.7 kg CO₂e/kWh) | Central Electricity Authority (CEA), Govt. of India |
| Indian EV lifecycle | IEA (2023) Global EV Outlook · TERI India lifecycle analysis |
| Vehicle per-km factors | UK DESNZ GHG Conversion Factors · India-adjusted for EV |
| Water exclusion rationale | Hoekstra & Mekonnen (2012), *PNAS* |

---

## 🗺️ Roadmap

| Done ✅ | Next 🔜 |
|---|---|
| Tap-based food logging (14 categories) | Appliance-level electricity breakdown |
| Household mode with private waste tracking | Shopping & consumption category |
| Non-commute travel with fuel type memory | Household aggregate opt-in view |
| Single-bill electricity with India grid factor | Offline-first PWA |
| Rolling 7-day same-weekday average engine | Monthly summary export cards |
| Swap-based suggestion engine | |
| Quick Check + Start Tracking dual modes | |

---

## 📄 License

MIT © 2025 · Built with Google Antigravity for [Hack2skill PromptWars Virtual — Challenge 3](https://hack2skill.com/event/pwvirtual1)
