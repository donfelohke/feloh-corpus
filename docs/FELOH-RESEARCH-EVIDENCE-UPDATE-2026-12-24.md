# FELOH — 24 December 2026 Research Evidence Update

**Status:** EVIDENCE UPDATE / CROSS-PROJECT ROUTING  
**Scope:** PAPSS–Pesalink, GNU Taler, movement notation tooling, OpenXR and NVIDIA XR developments.  
**Evidence cut-off:** 24 December 2026.  
**Boundary:** This is a source-led update, not a complete legal, financial, geopolitical or technical audit. Institutional announcements are identified as self-reported; no implementation or adoption is implied.

## 1. Executive findings

1. **A concrete Kenya–continental payment connection now exists in the public record.** PAPSS announced a Pesalink partnership on 26 February 2026. Its announcement describes 24/7 cross-border payments into Kenyan banks and mobile-money operators, local-currency settlement, and connectivity from 80+ Pesalink participants to 160+ PAPSS participants. This is a connectivity announcement; it does not establish the number of Kenyan merchants actively using the service, actual corridor volumes, pricing, settlement performance or customer outcomes.
2. **PAPSS network expansion and PAPSS usage must be measured separately.** PAPSS reported 28 countries, 190+ banks/fintechs and 16 switches after BEAC joined in July 2026. A September 2026 press release syndicated through Zawya reported 30+ countries, 24 central banks, 200+ institutions and strong year-on-year percentage growth. The later figures are issuer-reported, with no absolute transaction base or audited public time series in the cited release. Do not turn percentage growth into a scale claim without denominators.
3. **GNU Taler is not a cryptocurrency and is not a replacement for central-bank settlement.** Its documented architecture uses conventional money and banking rails around an exchange; customers withdraw digital cash, pay merchants, and merchants redeem funds. Exchange operation can constitute regulated payment-service activity and may require banking/payment licences depending on jurisdiction and structure.
4. **The Microsoft Labanotation Suite is a real, identifiable repository.** It is an Applied Robotics Research Library focused on gesture authoring for service robots. Its Kinect-based capture/editor and LabanEditor tools operate on joint-position CSV data, with a documented upper-torso scope. It is not a complete dance notation authoring environment or evidence of full-body Kinetography support.
5. **Movement tooling is heterogeneous.** LabanWriter is legacy Macintosh software whose published requirements stop at older macOS versions; KineScribe is an iPad score editor for Labanotation, Motif and Language of Dance; VideoAnnotator 1.6.0 is a recent behavioural-video annotation toolkit, not a Labanotation editor. These tools solve different problems.
6. **OpenXR and Linux XR have materially advanced.** Khronos' public changelog records OpenXR 1.1.65 (16 October 2026). Monado remains an open-source OpenXR runtime, but device, driver, compositor and extension support still require target-specific qualification.
7. **NVIDIA XR integration has new options but increases vendor coupling.** OVXR 0.1 entered early access in October 2026 to connect Omniverse RTX scenes to OpenXR headsets. Kit 110.4 release notes describe point-cloud and virtual-factory workflow improvements. Neither changes WARENA's standards-led, local-first baseline.

## 2. PAPSS and Kenya: evidence and implications

### 2.1 Verified public announcements

- PAPSS announced on 26 February 2026 that Pesalink became a technical connectivity provider. The announcement says 80+ Pesalink participants would be connected to 160+ PAPSS participants and describes instant, 24/7 cross-border payments into Kenyan banks and mobile-money operators in local currencies.
- PAPSS announced on 8 July 2026 that the Bank of Central African States (BEAC) had joined, connecting the CEMAC regional central bank and its six member states. The announcement reported 28 African countries, 190+ commercial banks and fintechs, 16 switches and a termination footprint of 250+ additional institutions.
- A 11 September 2026 PAPSS press release syndicated through Zawya reported a network of 30+ countries, 24 national/regional central banks, 200+ banks and payment service providers, and 16 switches. It also reported approximately 1,000% growth in transaction volume and 120% growth in transaction value across comparable 2025/2026 periods. These are PAPSS-reported percentages; the release does not provide the absolute baseline, corridor breakdown, methodology or independent audit.

### 2.2 What these facts do and do not establish

They establish a meaningful institutional and technical connection between Pesalink and PAPSS, and continued network expansion. They do **not** establish:

- that all connected participants are live, enabled for every product or transacting at material scale;
- that every Kenyan bank, SACCO, fintech or mobile-money operator is directly reachable;
- that consumer fees, SME costs or FX spreads are lower in every corridor;
- that settlement is always instant from end to end, including compliance holds and liquidity constraints;
- that all local-currency corridors have symmetric liquidity or market depth;
- that PAPSS has replaced correspondent banking, SWIFT messaging or dollar funding;
- that transaction growth is broadly distributed across countries or user segments.

PAPSS describes a centralised financial-market infrastructure working with central banks, with IPS, African Currency Marketplace (PACM) and PAPSSCARD products. Its public description refers to coordinated end-of-day net settlement with participating central banks. That architecture must be assessed as a regulated, institutionally governed system—not as a peer-to-peer network.

### 2.3 Kenya case-study workplan

The next evidence collection should cover:
1. Pesalink's technical and legal role, scheme rules and participation criteria.
2. Which Kenyan banks, fintechs, SACCOs and telcos are actually enabled for PAPSS-originated payments.
3. The initial live corridors, currencies, transaction types and operational launch dates.
4. End-to-end fees, FX conversion rates/spreads, limits, settlement windows and liquidity arrangements.
5. Reversals, refunds, errors, sanctions screening, AML/CFT and complaints handling.
6. Real transaction counts and values by corridor, with comparable periods and denominators.
7. Comparison against correspondent banking, card networks, M-PESA remittance flows and other domestic rails.
8. Effects on Kenyan SMEs and regional traders, not only institutional connectivity.

**Research disposition:** high-priority case study. No NAKEBUSEN payment integration, merchant pilot or change to its checkout path is authorised by this report.

## 3. GNU Taler and GNUnet: system boundaries

GNU Taler's documentation describes a privacy-preserving electronic payment system using conventional money. The exchange receives traditional bank transfers and issues digital cash; customers can pay merchants without the merchant receiving the customer's identity through the payment itself; merchants redeem funds through the exchange. The merchant remains accountable for taxation and applicable law.

Important architectural consequences:

- Taler is a **payment protocol/system**, not a monetary sovereign issuer and not a cryptocurrency.
- An exchange must hold conventional bank funds corresponding to digital cash liabilities and needs reliable bank-wire integration.
- The exchange's auditor verifies signatures, totals, balances, revenue and risk exposure.
- Exchange operation is a financial service. GNU Taler's own operator manual warns that a payment-service/banking licence may be required.
- Privacy of the payer does not mean anonymity of the merchant, exchange operator or all network metadata.
- Taler does not itself supply central-bank money, cross-border FX liquidity, a national payment switch or a regulatory authorisation.

GNUnet is a separate decentralised network and protocol ecosystem. Its privacy, identity, naming and communication functions should not be conflated with Taler's exchange and merchant-payment roles.

**Integration hypothesis:** study Taler as a merchant-facing privacy layer that could coexist with licensed Kenyan banking/mobile-money/PAPSS rails through a lawful bank or payment-provider integration. First resolve local licensing, custody, banking access, KYC/AML allocation, consumer protection, refunds, taxation, currency conversion and operational resilience. Do not assume a direct PAPSS connector exists.

## 4. Movement notation and annotation: tool identity correction

The exact Microsoft project is **Microsoft Applied Robotics Research Library — LabanotationSuite**. Its repository describes:
- KinectReader / KinectCaptureEditor workflows using joint-position CSV, with optional video/audio on a timeline;
- LabanEditor, a Python GUI that extracts candidate keyframes from Kinect joint data and supports human selection/editing;
- JSON gesture output for robot gesture interpretation and PNG chart output;
- a stated current scope focused on upper human torso movement.

This is useful precedent for a computational pipeline from measured joints to candidate Laban-derived gesture representation with human editing. It is not a full Labanotation score editor, not a comprehensive Laban Movement Analysis implementation, and not a validated dance-capture system. Verify repository activity, dependencies, Kinect hardware assumptions, licence and buildability before reuse.

Other distinct tools:
- **LabanWriter:** historical Macintosh Labanotation editor with more than 700 symbols; its published download notes older macOS compatibility (10.12.3 or earlier). Treat as a legacy format/workflow reference, not a dependable modern platform without testing.
- **KineScribe:** iPad application for reading and editing structured Labanotation, Motif and Language of Dance scores. It is a specialist notation workflow and a key practitioner/tool comparator.
- **VideoAnnotator 1.6.0:** a reproducible behavioural-video annotation toolkit, released 18 October 2026. Its own release description calls 1.6.0 a consolidation release and says the viewer redesign is expected in 1.7.0. Evaluate for event annotation and research workflow, not as a substitute for notation semantics.
- **ELAN, BORIS, CVAT, Label Studio and VGG Image Annotator:** compare as general temporal/video annotation tools. Their existence does not establish Laban notation semantics.

### GENJE/Kinetography Lab consequence

Keep at least four layers distinct: source media; instrument/model-derived observations; human annotations; and human-authored notation/interpretation. A pose model or joint trajectory is not a dance score. A Labanotation symbol is not raw sensor ground truth. Preserve original files and provenance, and report transformations and semantic loss.

## 5. OpenXR, Monado and Omniverse update

- Khronos' OpenXR documentation changelog records **OpenXR 1.1.65 dated 16 October 2026**, including new ratified extensions and clarifications. The specification changelog is the authority for API changes; vendor product pages are not substitutes.
- Monado describes itself as an open-source OpenXR runtime for GNU/Linux, Android and Windows development, with many hardware drivers currently Linux-focused. Its getting-started documentation notes the loader/runtime split and concrete Vulkan/graphics requirements. No generic prebuilt binaries are promised in its getting-started page.
- NVIDIA announced **OVXR 0.1 early access on 27 October 2026**, a C/Python library to present Omniverse RTX scenes on OpenXR headsets. It requires matching OVRTX and OVStage packages, a separately installed OpenXR runtime and supported x86_64 packages; APIs may change before general availability.
- NVIDIA Kit 110.4 release notes (October 2026) highlight point-cloud streaming, generative/CUDA meshing and virtual-factory integration. This is a platform capability update, not proof of suitability for WARENA's target hardware or Guix.
- OpenUSD remains an interoperable scene-description framework; Omniverse is a platform/ecosystem built around it. Adopting USD does not require adopting Omniverse.

### WARENA disposition

Retain OpenXR + Monado as the principal standards-based Linux runtime investigation. Keep OpenUSD and glTF as distinct interchange tools; Blender as a content pipeline; Godot/Bevy as engine candidates. Treat OVXR/Omniverse as optional comparative integrations requiring explicit licence, hardware, build, data portability and network-dependency review. No adoption, package qualification or deployment is claimed.

## 6. Political-economy research: next analytical discipline

The monetary-order work must avoid slogans and monocausal explanations. Build a claim ledger separating:
- legal and institutional arrangements (Bretton Woods, IMF Articles, central-bank mandates, payment-system rules);
- market mechanisms (reserve demand, trade invoicing, FX liquidity, debt denomination, correspondent banking);
- measured observations (currency shares, payment flows, reserves, commodity invoicing, debt service);
- state policy and coercive instruments (sanctions, export controls, conditionality);
- theory and interpretation (imperialism, dependency, unequal exchange, technofeudalism).

For the petrodollar question, distinguish the post-1971 dollar-centred monetary system, oil pricing/invoicing practices, US-Saudi arrangements and broader energy-market liquidity. Do not reduce dollar international status to a single secret or treaty. For BRICS, distinguish announcements, payment interoperability, local-currency settlement, reserve assets and an actual common currency. For PAPSS, distinguish African payment routing and local-currency settlement from monetary union or common currency.

## 7. Source register

1. PAPSS, “Pesalink and PAPSS Unlock Cross-Border Payments in Local Currencies in Kenya,” 26 February 2026: https://papss.com/media/pesalink-and-papss-unlock-cross-border-payments-in-local-currencies-in-kenya/
2. PAPSS, “BEAC Joins PAPSS,” 8 July 2026: https://papss.com/media/beac-joins-papss-connecting-payments-between-cemac-and-the-rest-of-africa/
3. PAPSS, “About us” / system description: https://papss.com/about-us/
4. PAPSS September 2026 growth statement (syndicated): https://www.zawya.com/en/press-release/africa-press-releases/pan-african-payment-and-settlement-system-papss-targets-accelerated-adoption-and-transaction-growth-as-network-expands-across-africa-560220
5. GNU Taler documentation: https://docs.taler.net/
6. GNU Taler Exchange Operator Manual: https://docs.taler.net/taler-exchange-manual.html
7. Microsoft Applied Robotics Research Library — LabanotationSuite: https://github.com/microsoft/LabanotationSuite
8. Ohio State University — LabanWriter: https://dance.osu.edu/research/dnb/laban-writer
9. Reed College — KineScribe: https://www.reed.edu/kinescribe/
10. VideoAnnotator 1.6.0, Zenodo, 18 October 2026: https://zenodo.org/records/23457429
11. Khronos OpenXR documentation changelog: https://github.com/KhronosGroup/OpenXR-Docs/blob/main/CHANGELOG.Docs.md
12. Monado developer site: https://monado.freedesktop.org/
13. Monado getting started: https://monado.freedesktop.org/getting-started.html
14. NVIDIA OVXR early access announcement, 27 October 2026: https://forums.developer.nvidia.com/t/introducing-ovxr-early-access-bring-omniverse-rtx-scenes-to-vr-and-ar/387141
15. NVIDIA Omniverse Kit release notes: https://docs.omniverse.nvidia.com/dev-guide/latest/release-notes.html
16. OpenUSD developer overview: https://developer.nvidia.com/openusd

## 8. Follow-up evidence requests

- Obtain PAPSS/Pesalink scheme and operational documentation, including live corridors, tariffs, settlement and performance data.
- Obtain Central Bank of Kenya and relevant regulator material on cross-border payment participation and any Taler-like exchange/operator requirements.
- Inspect the exact Microsoft LabanotationSuite repository history, licence, dependency versions and runnable examples.
- Conduct practitioner review with qualified notators and score users before selecting a notation editor.
- Pin OpenXR 1.1.65, Monado revision, driver stack and target hardware for a reproducible compatibility test.
- Obtain OVXR 0.1 package/licence requirements and test only if an appropriate NVIDIA RTX environment is available.

**Disposition:** research updated; technical and institutional facts are better bounded; all adoption, deployment, procurement and commercial decisions remain open and separately gated.
