# peristaltic-pump-5to1-gear
## My Engineering Contributions vs. Base Design
The core peristaltic pump head is adapted from an existing open-source parametric design. My original contributions focus on the mechanical drivetrain, actuation, and cost-reduction redesign:
- **Custom 5:1 Planetary Gear Set:** Designed and integrated a 5:1 planetary gearbox for torque multiplication, enabling reliable fluid delivery using a smaller, lower-cost motor.
- **Motor-to-Gear & Gear-to-Pump Drive Mechanism:** Engineered the custom meshing interfaces, coupling geometry, and mounting hardware to align the motor shaft, planetary gear stage, and pump rotor.
- **Electronics & Control:** Built the custom circuit architecture and Arduino C++ control code to drive the pump at **$32.45/unit total BOM cost**.

## Attribution & Credits
This project builds upon the open-source parametric peristaltic pump design shared by the original creator:
- **Original Parametric Pump Design (Thingiverse):** [Thing #5409562](https://www.thingiverse.com/thing:5409562)
- **Reference Build Video (YouTube):** [Parametric Peristaltic Pump Video](https://www.youtube.com/watch?v=2UYmvd_jUCE)
## Bill of Materials Summary

**Total Bulk Upfront Cost:** $240.62 | **Amortized Cost per Pump (9-Pump System):** ~$32.45 *(before tax/shipping)*

| Category | Cost / Pump ($) | Key Components |
| :--- | ---: | :--- |
| **Electronics** | $15.04 | TMC2209 Driver ($6.61), Mean Well 24V PSU ($3.72), STM32 Nucleo-F446RE ($2.09), Power Cord ($1.22), 22 AWG Wire ($0.45), Perfboard ($0.28), 100 µF 35V Cap ($0.27) |
| **Motion** | $6.80 | NEMA 17 Stepper Motor ($4.72), 5 mm Hex Coupling Shaft ($1.24), 608RS Bearings ×11 ($0.84) |
| **Structure** | $4.75 | SUNLU PETG Filament, ~500 g ($4.75) |
| **Fasteners** | $5.28 | M8×18 mm Dowel Pins ($1.74), M8×1.25 Bolts ($1.35), M3 Heat-Set Inserts ($1.00), M3 SS Screws/Nuts ($0.86), M8×1.25 Hex Nuts ($0.33) |
| **Fluidics** | $0.98 | 1/8" ID × 1/4" OD TPV Tubing, ~2 ft ($0.98) |
| **Total** | **$32.45** | *Full line-item breakdown and supplier links in [`PumpBOM_cleaned.csv`](./PumpBOM_cleaned.csv)* |
(Note: The category subtotals above are rounded individually to two decimal places—double-
