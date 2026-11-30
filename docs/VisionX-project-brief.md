# VisionX: complete project brief

> **Purpose of this file.** A single, self-contained description of the VisionX project so that any person or AI model can understand it without other context. Facts are separated from plans and estimates. Items marked **[VERIFY]** still need confirmation from the team; items marked **[X]** are unknown and must be filled in.
>
> Last updated: 30 November 2026.

---

## 1. One-line summary

VisionX is an AI crop-monitoring platform that turns photos from a **low-cost RGB drone** or a **phone camera** into a color-coded **field health map** and a **disease diagnosis** in Azerbaijani, so farmers in **Karabakh and across Azerbaijan** can find crop problems before they spread and treat only the affected areas.

- Live website: https://visionx-ai-seven.vercel.app
- Product page: https://visionx-ai-seven.vercel.app/mehsul.html
- Live demo app: https://visionx-ai-seven.vercel.app/app/
- Team: **Lunex** (4 students, Baku), Linktree: https://linktr.ee/lunexcommunity
- Contact: lunexofficial02@gmail.com
- Code repository: `luvwincii/visionx_ai` (GitHub)

---

## 2. The problem

- A farmer with tens of hectares cannot walk the whole field every day.
- Disease, pests and water stress usually start in one corner of a field and are noticed only after they have spread.
- Because the exact location is unknown, pesticide is sprayed on the whole field.
- The farmer loses three ways: part of the harvest is lost, money is wasted on extra chemicals, and the soil and environment receive an unnecessary chemical load.
- Existing options each have a weakness:
  - **Satellite images:** cheap, but delayed by days and too coarse for small problems.
  - **Multispectral drones:** accurate, but cost **8,000 AZN or more**.
  - **Agronomist visits:** can diagnose disease, but every visit costs time and money.
- Karabakh context: new farms and agroparks are being built on recovered land, where early-season losses are costly and agronomists are scarce.

---

## 3. The solution

1. **Capture.** Fly an ordinary, low-cost RGB drone over the field, or photograph a sick-looking leaf with a phone.
2. **Analyze.** AI turns the image into a map and a diagnosis in a few seconds, directly on the device.
3. **Act.** The app explains in Azerbaijani what the problem is, where it is and what to do. The farmer inspects and treats only the red zones.

Key differentiators:
- Works with a **cheap RGB camera** (no multispectral sensor needed).
- Answers **both** "where is the problem?" (drone map) and "what is the problem?" (leaf diagnosis and drone cause detection).
- **Runs offline in the browser**: images are not uploaded to a server, which suits rural fields with poor internet and protects farmers' data.
- **Azerbaijani-language** explanations and an AI assistant.

---

## 4. Product (what exists today)

### 4.1 Website and web app
- Static website and a progressive web app (PWA), hosted on Vercel. No app-store install is needed; it opens in any phone or computer browser.
- AI models run on the device through ONNX Runtime Web. They are downloaded on first use, then cached by a service worker so the app works offline.
- "Sahələrim" (My fields) section stores analysis history on the device.

### 4.2 Drone / field mode
- Input: an RGB drone photo or orthophoto.
- Output: a green / yellow / red health map, zones (A1–F6 grid), percentage of each class and recommendations.
- Method: vegetation cover from the ExG index and health from the VARI index, aggregated per block (`web/assets/js/fieldmap.js`).
- **"Find causes with AI" button (beta):** a segmentation model marks five field problems on the image: drydown, waterlogging (water), weed clusters, nutrient deficiency and planter skips.

### 4.3 Phone / leaf mode
- Input: a close-up photo of a leaf.
- Output: crop, disease name, model confidence, alternative diagnoses, explanation and concrete steps in Azerbaijani.
- Covers **48 diagnoses across 15 crops** (plus a "not a leaf" class): apple, blueberry, cherry, corn, **cotton**, **grape**, orange, peach, pepper, potato, raspberry, soybean, squash, strawberry, tomato.

### 4.4 AI assistant
- "Ask VisionX" chat on the result screen, powered by Google Gemini through a Vercel serverless function (`web/api/chat.js`).
- It answers follow-up questions in Azerbaijani, based on the VisionX result.
- Uses free-tier Gemini models with fallbacks. The API key is stored only on Vercel. On the free tier, Google may use submitted text to improve its products.

### 4.5 Drone package (planned hardware offer)
- A low-cost RGB drone kit, **DJI Mini class**: about 249 g, 48 MP camera, ~30 minutes of flight, 3 batteries and charger.
- The kit costs about 2,000 AZN (US retail of a DJI Mini 4 Pro Fly More combo, ~$1,160–1,200). **[VERIFY local Azerbaijani price, customs and VAT.]**
- Capacity: about **15–20 ha per battery** and **60–100 ha per day**.
- Package includes flight-route setup and 1 day of farmer training.

---

## 5. AI models and measured results

All numbers below were measured on test images the models never saw during training.

### 5.1 Leaf disease model
- Architecture: **DINOv2-small**, fine-tuned end to end (Apache-2.0 base model). Trained on Kaggle GPUs.
- Training data: PlantVillage, PlantDoc (train split), cotton field images (Bangladesh), grape, and a "not a leaf" class (Imagenette).
- Deployed as int8 ONNX, **24 MB**, running in the browser.

| Test set (not used in training) | Top-1 | Top-3 | Healthy vs diseased |
|---|---|---|---|
| **PlantDoc, 637 real field photos** | **74.6% (~75%)** | **94.3%** | **97.6%** |
| Cotton | 99.1% | 100% | 99.3% |
| Grape | 98.9% | 99.8% | 99.8% |
| PlantVillage | 99.2% | 99.9% | 99.9% |
| Not a leaf | 100% | – | – |

Comparison on the same 637 PlantDoc photos (open models from Hugging Face):

| Model | Top-1 |
|---|---|
| **VisionX** | **74.6%** |
| DINOv2-small plant disease model (rodynaemad, best independent open model) | 38.5% |
| MobileNetV2 plant disease model (linkanjarad) | 27.0% |
| Swin-Tiny plant disease model (plantdoctor) | 25.6% |
| ResNet18 (neghani; trained on PlantDoc, so possible test leakage) | 56.4% |

The headline "75% vs 39%" compares VisionX with the best independent open model.

### 5.2 Drone segmentation model (field problem causes)
- Architecture: **SegFormer** (MiT-B3 encoder, NVIDIA) with a lightweight decoder.
- Training: about 57,000 tiles from **Agriculture-Vision 2021** (RGB only). About 5 hours on 2×T4 GPUs, plus ~1.75 hours of continued training. Total roughly 7 hours.
- Deployed as int8 ONNX, **49 MB**, in the browser; about 4–10 seconds per image.
- Classes: drydown, nutrient deficiency, weed cluster, water (waterlogging), planter skip. Storm damage is disabled because there were too few training samples.

| Metric (held-out test tiles) | Result |
|---|---|
| Mean pixel IoU, 800 test tiles | **0.56** (first model: 0.34) |
| Mean pixel IoU, 240 test tiles | 0.52 |
| Zone-level F1 (4×4 grid, 800 tiles) | **0.76** |
| Water IoU (most reliable class) | 0.91 |

For context, the best Agriculture-Vision challenge results are about 0.55–0.58 mIoU, using RGB plus near-infrared and all classes. This is not a direct comparison.

### 5.3 Important limitations (be honest about these)
- **The drone model has not yet been tested on Azerbaijani fields.** Its images are US aerial imagery (10–20 cm/pixel).
- The Agriculture-Vision data and the SegFormer weights are licensed for **non-commercial research only**. Current use is limited to a student competition and an exhibition demo. Commercial use requires retraining on own or licensed data.
- The leaf model is strongest on lab-style images. Real field photos are harder, which is why 75% is the honest headline.
- Company accuracy claims of competitors mentioned in this file are mostly self-reported.

---

## 6. Milestones and traction (facts as stated by the team)

- Working MVP: website, web app, both AI models and the AI assistant are live.
- **Accepted into the International Bank of Azerbaijan's startup incubation program.** [VERIFY official program name]
- **Data-sharing agreement with Azerbaijan's Agrarian Innovation Center**, which agreed to share Azerbaijani agricultural data. [VERIFY official English name] The data has **not yet** been received or used.
- Pitch deck prepared for a company that may send selected projects to an **exhibition in China**. [VERIFY status; not confirmed]

---

## 7. Business model (current version)

| Offer | Price | Notes |
|---|---|---|
| **Drone package** (one-time) | **2,500 AZN** (from) | Low-cost RGB drone, setup, 1 day of training, **first season of analysis free** |
| **Analysis subscription** (every season) | **5 AZN / ha** | From the second year. A 100 ha farm pays 500 AZN per season |
| **Drone service** (for small farmers) | **15 AZN / ha per season** | 12 flights plus analysis per season; no need to buy a drone |

- Comparison: in the US, a drone scouting service costs about 20–37 AZN/ha **per single flight**. VisionX offers a whole season (12 flights) for 15 AZN/ha because it uses cheap drones.
- One drone can serve several neighboring farms.

---

## 8. Market

Source for land and enterprise numbers: State Statistics Committee of Azerbaijan, 2024 publication (2023 data). Market values are a VisionX calculation: area × 5 AZN/ha subscription.

| Item | Value |
|---|---|
| Cropland, Karabakh and East Zangezur | **215,000 ha** |
| Cropland, all of Azerbaijan | **1.5 million ha** |
| Registered agricultural enterprises | **1,203** |
| Annual subscription market, Karabakh | **~1.1 million AZN** |
| Annual subscription market, Azerbaijan | **~7.5 million AZN** |
| 3-year target | **75,000 ha** (~5% of Azerbaijan's cropland) → **~375,000 AZN/year** from subscriptions alone, plus drone packages and services |

Go-to-market: start in Karabakh, where new fields and agroparks are being built and the state is preparing a smart-agriculture subsidy mechanism, then expand to the rest of Azerbaijan.

---

## 9. Competition

| Method | Speed | Equipment | Diagnosis / cause |
|---|---|---|---|
| **VisionX** | Seconds | Cheap drone (~2,000 AZN) or phone | Yes |
| Multispectral drone | Fast | Multispectral, 8,000 AZN+ | No (indices only) |
| Satellite images | Days of delay | None | No |
| Agronomist visit | Slow | None | Yes |

International reference companies (for context and ideas): Taranis, AgroScout, Aerobotics, Plantix, EOS Crop Monitoring, Sentera, Ceres AI, Trapview.

---

## 10. Pilot plan and ask

- **Pilot:** one season in Karabakh, **300 ha**, **5 participants (4 farmers + 1 agropark)**, a flight every 2 weeks from April to September.
- One low-cost drone can cover the 300 ha in 1–2 days.
- **Investment requested:** the deck currently shows **8,000 AZN**. [VERIFY breakdown. An earlier version was 12,000 AZN: 2 drone kits ~4,000, local data collection and agronomist labeling 3,000, field trips 3,000, server and other 2,000.]
- **Non-financial asks:**
  - introductions to Karabakh agroparks and farmers;
  - contact with the Ministry of Agriculture regarding the smart-technology subsidy;
  - exhibition participation and meetings with drone manufacturers (China).

---

## 11. Roadmap

- **Now (done):** website and app live; leaf model at 75% on real field photos; drone AI model tested; AI assistant working.
- **Next:** pilot season in Karabakh (300 ha, 4 farmers and 1 agropark); retrain and validate the models on Azerbaijani images, including data from the Agrarian Innovation Center.
- **Later:** wheat model; drone package and subscription sales; expansion from Karabakh to all of Azerbaijan.

---

## 12. Team (Lunex)

| Name | Role |
|---|---|
| Elxan Ağakişiyev | Product Owner, AI Architect |
| İnci Abdulazizova | Project Manager |
| Əli Səfərov | Business Analyst |
| Ömər Sultanlı | Engineer |

---

## 13. Potential reach and future outcomes (estimates and ideas, not achievements)

**Where VisionX can be used:**
- Karabakh reconstruction: new agroparks and farms.
- Key national crops: cotton and grape (already supported), then orchards, vineyards and wheat.
- Small farmers: free, offline phone diagnosis in Azerbaijani.
- Drone service providers: one drone serving several farms.
- Agronomists and extension services: faster scouting.
- Future: insurers, banks and government programs (field health reports for crop insurance, lending and subsidies).

**Scale estimates:**
- One drone can monitor roughly **600–1,000 ha per season** with a flight every two weeks (team estimate from 60–100 ha/day).
- The 75,000 ha target would need about **75–125 drones**.
- Phone mode needs no hardware, so reach is limited mainly by awareness.

**Possible future outcomes and features:**
1. First locally validated model and published local accuracy.
2. Measured pilot impact: pesticide savings and earlier detection versus traditional scouting.
3. An open Azerbaijani crop-disease dataset or a short research paper.
4. Spot-spraying maps for spraying drones (treat only flagged zones).
5. Early-warning alerts: compare repeat flights and send district-level disease alerts.
6. WhatsApp and voice access: send a photo, get a spoken Azerbaijani answer.
7. "Send to agronomist" button when model confidence is low.
8. Partnerships with drone makers, the Ministry of Agriculture and insurers.
9. Long term: neighboring countries with similar crops (potential only).

---

## 14. Technical stack (for developers)

- Frontend: static HTML, CSS and JavaScript (no build step), PWA with a service worker.
- In-browser AI: ONNX Runtime Web (WASM); models in `web/models/`.
- Leaf model: `web/models/visionx-leaf.onnx`, labels `labels.json`, metrics `metrics.json`, code `web/app/classifier.js`.
- Drone cause model: `web/models/visionx-field-seg-int8.onnx`, `field_labels.json`, code `web/app/fieldai.js`.
- Health map: `web/assets/js/fieldmap.js` (ExG and VARI indices).
- AI assistant: `web/api/chat.js` (Vercel function, Gemini).
- Training and evaluation: `ml/` (Kaggle scripts, ONNX export, evaluation). Results in `ml/*.json`.
- Hosting: Vercel.

---

## 15. Key documents

- `README.md`: technical overview (in Azerbaijani).
- `docs/VisionX-pitch-deck.pdf` and `docs/pitch-script.md`: original pitch deck and speaker script.
- `docs/VisionX-pitch-deck-v2.pdf` and `docs/pitch-script-v2.md`: reworked deck (v2) and script.
- `docs/VisionX-website-slide.pdf`: standalone website product slide.
- `web/credits.html`: data and model sources and licenses.
