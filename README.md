# LITF — Low-Immersion Thermal Fryer

**Working name:** LITF (placeholder, can be renamed)
**Status:** Concept / pre-prototype
**License:** Public domain (CC0 / patent dedication)

---

## Concept

A countertop cooking appliance that combines the dry-heat searing of an air fryer with the Maillard-crust formation of a deep fry, using 90% less oil than traditional submergence frying. Designed to produce restaurant-quality fried textures at home without the safety, smell, and cleanup drawbacks of a deep fryer.

## How It Works

A high-velocity convection chamber (the "air fryer" core) circulates 400°F air around the food. A heated oil reservoir with an integrated atomizing nozzle continuously mists a fine spray of high-smoke-point oil (avocado, refined peanut) onto the food surface as it cooks. The combination produces:

- **Continuous oil film** that drives Maillard browning and crust formation
- **Hot air circulation** that crisps the oil layer and drives off excess moisture
- **No submersion** — the food never sits in pooled oil
- **Oil consumption:** 1-2 tbsp per cooking cycle vs. 6-8 cups for a deep fryer

## Target Use Cases

1. **Frozen foods** — fries, chicken nuggets, wings, mozzarella sticks (better than air fryer, faster than deep fryer)
2. **Fresh proteins** — wings, shrimp, small cuts of fish, katsu-style breaded items
3. **Reheat** — fried foods come back to crisp instead of going soggy (the real killer app)
4. **Vegetables** — Brussels sprouts, green beans, sweet potato fries

## Technical Specification

| Spec | Value | Notes |
|------|-------|-------|
| Power | 1500W | Standard US outlet |
| Voltage | 120V / 60Hz | US version; 220V for EU/Asia |
| Capacity | 3.5 qt / 3.3L | Single zone, basket-style |
| Temperature range | 200-450°F | Higher than typical air fryer |
| Air circulation | Dual fan, top + back | For even coating |
| Oil capacity | 50mL reservoir | ~30-40 cook cycles per fill |
| Oil misting rate | 0.5-2 mL/min | Variable, recipe-dependent |
| Cooking chamber | Non-stick ceramic-coated aluminum | PTFE-free preferred |
| Noise | <65 dB | Quieter than most air fryers |
| Weight | 8-10 lbs | Countertop-friendly |
| Footprint | 12" x 14" x 11" | Fits under standard cabinets |
| Display | Touch LCD | Presets + custom mode |
| Connectivity | WiFi optional | App with recipes + firmware updates |
| Materials | BPA-free, PTFE-free, food-grade stainless | Compliance: FDA, CE, CCC |

## Bill of Materials (BOM)

**Core components (estimated Shenzhen sourcing):**

| Component | Source | Est. Unit Cost |
|-----------|--------|----------------|
| Heating element (1500W) | Midea / local OEM | $4-6 |
| Convection fan + motor | Sunon / Delta | $3-5 |
| Oil reservoir (50mL) | Custom injection-molded PPS | $1.50-2 |
| Atomizing nozzle (ultrasonic) | Spraymor / TDK piezo | $2-4 |
| Oil pump (peristaltic, micro) | Shenzhen OEM | $3-5 |
| Oil heater (50W cartridge) | Generic | $1-2 |
| Cooking basket (mesh) | Stainless 304 | $3-5 |
| Chamber housing | ABS + aluminum | $8-12 |
| Control PCB | Tuya/SmartLife or custom | $5-10 |
| LCD touch panel | 2.8" TFT | $4-7 |
| Housing/exterior | Injection-molded PP/ABS | $10-15 |
| Wiring, sensors, misc | NTC thermistor, microswitches | $3-5 |
| **Total BOM** | | **~$50-80** |

**Target retail:** $199-249 (vs. $80-150 for air fryer, $60-100 for deep fryer)

**Margin at $199 retail:** ~$50-70 wholesale / $100-130 gross margin per unit after BOM, assembly, packaging, shipping.

## Differentiators vs. Existing Products

| Feature | Air Fryer | Deep Fryer | LITF |
|---------|-----------|------------|------|
| Texture quality | Good (dry) | Best (wet) | Best (mist + air) |
| Oil used | 0-1 tbsp | 6-8 cups | 1-2 tbsp |
| Safety | High | Low (hot oil) | High |
| Smell | Low | High | Low |
| Cleanup | Easy | Hard (oil bath) | Medium (oil film) |
| Energy use | 1500W | 1500-1800W | 1500W |
| Cook time | 15-25 min | 5-10 min | 8-15 min |

## Manufacturing Notes (for Shenzhen sourcing)

**Recommended factory profile:**
- 5000+ sqm facility
- Existing OEM relationships with Midea, Joyoung, or similar small-appliance brands
- In-house injection molding (for housing) OR close relationship with a mold shop
- SMT line for PCB assembly
- UL/CE/CCC certification experience

**Minimum order quantity (MOQ):** 1000-2000 units for first production run

**Lead time:** 60-90 days from PO to first delivery (including tooling)

**Key certifications needed:**
- UL 1082 (US, stationary cooking appliances)
- CE / LFGB (EU)
- CCC (China domestic)
- FDA food-contact compliance for chamber and basket

**IP risk:** No prior art on atomized-oil air frying that I'm aware of. Recommend freedom-to-operate (FTO) search before filing.

## Patent Dedication (Public Domain)

This design is dedicated to the public domain. To the extent a patent is filed on any embodiment of the LITF concept described herein, the inventor(s) dedicate all rights under that patent to the public, under the [Creative Commons CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) public domain dedication, or via formal patent dedication through the USPTO (or equivalent body).

**Implementation note:** To formally abandon patent rights, include the following language in any patent application:

> "The applicant hereby dedicates the entire term of any patent granted on this application to the public, pursuant to 35 U.S.C. § 253 or its international equivalent."

Or, alternatively, do not file a patent and rely on trade secret + first-mover advantage.

## Why Public Domain?

This is a simple enough concept that a determined engineer could reverse-engineer a working prototype from this document alone. Filing a patent would:
- Cost $15-30K in legal fees
- Take 2-3 years to grant
- Only block direct commercial competition in jurisdictions where it grants
- Provide marginal defensive value for a small team

Open-sourcing the design:
- Builds a community of users, modifiers, and recipe developers
- Prevents a large incumbent from locking it up
- Positions the inventor as a category-creator
- Allows manufacturers anywhere to produce compatible units
- Creates network effects for recipe/preset ecosystems

If commercialization is the goal, pursue it via speed-to-market and brand, not patents.

## Next Steps

1. Build a working prototype — $500-1500 budget, 2-4 weeks
2. Document the build with photos, video, BOM costs
3. Post on Hackaday, Reddit r/foodhacks, Hacker News
4. If traction, identify a Shenzhen factory via Made-in-China.com or Alibaba and request quotes
5. Consider crowdfunding (Kickstarter) for the first production run

---

**Author:** Open source, no attribution required.
**License:** CC0 1.0 Universal (public domain)
**Last updated:** 2026-06-06
