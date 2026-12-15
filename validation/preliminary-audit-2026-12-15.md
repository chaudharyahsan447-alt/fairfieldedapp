# Preliminary software audit — 15 December 2026

Source blob: 336cfbca9ae673fac1937b91cc8434d8b7a4c5a4

Not clinical validation. All 79 tools rejected blank initial inputs; 79 category assignments. Twelve tools use assigned component scores. Missing decision rules and source verification remain release blockers.

- BMI: PASS; expected prefix 20.0; actual 20.0 kg/m²
- Anion gap: PASS; expected prefix 12.0; actual 12.0 mmol/L (excluding potassium)
- Mean arterial pressure: PASS; expected prefix 80.0; actual 80.0 mmHg
- Shock index: PASS; expected prefix 1.00; actual 1.00 
- CURB-65: PASS; expected prefix 5 / 5; actual 5 / 5 — educational score only
- CRB-65: PASS; expected prefix 3 / 4; actual 3 / 4 — educational score only
- Wells PE: PASS; expected prefix 12.5; actual 12.5 / 12.5 — educational score only
- Wells DVT: PASS; expected prefix -2; actual -2 — educational score only
- Temperature conversion (C to F): FAIL; expected prefix 14.00; actual Complete all fields
- Glasgow-Blatchford: PASS; expected prefix 0 / 23; actual 0 / 23 — component total only

Expected values are developer-selected arithmetic examples, not independently adjudicated clinical cases. Glasgow-Blatchford maximum requires independent review. Negative temperature input rejected by generic numeric validator. Do not use for patient care. Require independent clinical review, DCB0129/DCB0160 applicability and MHRA assessment, hazard log, device/offline tests and Trust release approval.
