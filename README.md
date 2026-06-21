# CarbonLens

A personal carbon footprint tracker built around one idea:

> **Ask people only what they actually know, never what they'd have to guess.**

Most carbon trackers fail because they demand precision nobody actually has — exact grams of food eaten, exact minutes of travel, per-person electricity splits in a shared household. CarbonLens takes a different approach: simple, honest inputs (meal categories instead of grams, distance instead of speed, one shared electricity bill instead of guesswork), with every estimate clearly labeled by how confident it actually is — and that confidence improving as real data comes in over time.

Built as a submission for **Hack2skill's Virtual PromptWar — Challenge 3: Carbon Footprint Awareness Platform**, with new categories and features actively being added beyond the initial build.

---

## Why CarbonLens is Different

- **No false precision.**
  You'll never be asked to weigh your food or time your commute. Every number is honest about how rough or refined it is.

- **Tracks what's controllable.**
  Work/school commute and household water use are deliberately excluded—they're either non-negotiable necessities or already captured elsewhere in the model, not meaningful daily choices.

- **Household-aware, not individual-blaming.**
  Shared resources like electricity and home-cooked meals are tracked at the household level, never split in a way that unfairly blames one family member for shared appliance use.

- **Improves over time, transparently.**
  A rolling-average engine fills in missing days using your own recent patterns and clearly shows you when an estimate is a rough Day-1 guess versus a high-confidence, fully logged week.

- **Suggestions that respect your health, not just your carbon score.**
  Recommendations are framed as smart swaps (e.g., red meat → chicken/fish/eggs) rather than blunt "eat less" advice.

---

## ✨ Core Features

### 🍽️ Food Tracking

Tap-based logging across animal and plant categories, with emission factors grounded in real research. Unlisted or unusual foods are handled through a simple fallback: *Is it a ruminant, and roughly what size?*—so nothing the user eats is ever unsupported.

Households can optionally track shared meals through **Maker** and **Disposer** roles, capturing what was cooked and how it was portioned without ever turning it into a blame-based leaderboard.

### 🚗 Non-Commute Travel

- Log distance and mode of transport.
- Daily commute is intentionally excluded.
- Save personal vehicles once and reuse them.
- Supports petrol, diesel, CNG, and electric vehicles.

> **Note:** Electric vehicles in India are not zero-emission because of the current grid mix, but they are significantly lower-emission than petrol vehicles.

### ⚡ Household Electricity

A single monthly bill entry represents the whole household's footprint—never artificially divided between family members.

Optional appliance-level questions (such as AC usage) exist purely to power suggestions and never recalculate the actual total.

### 📈 Confidence-Aware Projections

Weekly, monthly, and yearly estimates are always shown alongside a confidence indicator—from rough Day-1 estimates to high-confidence, fully logged weeks.

### 💡 Daily Suggestions

Each day compares your log to the same day last week and surfaces one specific, actionable recommendation instead of generic advice.

---

## 🛠 Tech Stack

- React
- TypeScript
- Tailwind CSS
- Recharts

> *(Update this section to match whichever build—Bolt, Lovable, or Antigravity—was ultimately deployed.)*

---

## 🚀 What's Next

- Appliance-level electricity tracking (beyond AC)
- Shopping and consumption footprint
- Clothing and electronics emissions
- Deeper personalization in the suggestion engine
- Expanded food category coverage

---

## 🏆 About the Challenge

Built for **Hack2skill's Virtual PromptWar — Challenge 3: Carbon Footprint Awareness Platform**, designing a solution that helps individuals understand, track, and reduce their carbon footprint through simple actions and personalized insights.
