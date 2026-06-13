# Sustainability Calculations

## Flower Pouring Mechanism

| Parameter | Formula / Calculation | Result |
|-----------|-----------------------|--------|
| Screw Volume (V) | (22/7) × 0.4 × 0.4 × 30 | 15.08 cm³ |
| Screw Mass (m₁) | 15.08 × 7.85 | 118.38 g |
| Slider Bar Volume (V) | 6 × 5.6 × 0.8 | 26.88 cm³ |
| Slider Bar Mass (m₂) | 26.88 × 1.19 | 31.99 g |
| **Total Mass (m)** | 118.38 + 31.99 | **150.37 g (0.15037 kg)** |
| Frictional Force (F) | 0.3 × 0.15037 × 9.81 | 0.4424 N |
| Torque (T) | 0.4424 × 0.004 | 0.00177 Nm |
| Torque with F.S = 2 | 0.00177 × 2 | **0.00354 Nm** |
| Motor Selection | 12 V DC Geared Motor | 100 rpm, Torque ≥ 0.01 Nm |
| Adaptor Selection | 2000 mA × 1.2 | **12 V, 2.5 A Adaptor** |

---

## Aarti and Bell Mechanism

| Parameter | Formula / Calculation | Result |
|-----------|-----------------------|--------|
| Slider Volume (V) | 3.5 × 1 × 0.7 | 2.45 cm³ |
| Slider Mass (m₁) | 2.45 × 0.996 | 2.44 g |
| Crank Volume (V) | 5 × 1.5 × 0.8 | 6 cm³ |
| Crank Mass (m₂) | 6 × 1.523 | 9.14 g |
| Disc Volume (V) | (22/7) × 1.5 × 1.5 × 0.53 | 3.75 cm³ |
| Disc Mass (m₃) | 3.75 × 3.16 | 11.87 g |
| Clamp Mass (m₄) | Given | 10 g |
| Deepa Mass (m₅) | Given | 20 g |
| **Total Mass (m)** | 2.44 + 9.14 + 11.87 + 10 + 20 | **53.45 g (0.05345 kg)** |
| Frictional Force (F) | 0.5 × 0.05345 × 9.81 | 0.2622 N |
| Disc Radius (r) | 2.3 cm | 0.023 m |
| Torque (T) | 0.2622 × 0.023 | 0.00603 Nm |
| Torque with F.S = 2 | 0.00603 × 2 | **0.01206 Nm** |
| Motor Selection | 12 V DC Geared Motor | 100 rpm, Torque ≥ 0.02 Nm |
| Adaptor Selection | 2000 mA × 1.2 | **12 V, 2.5 A Adaptor** |

# Material Justification

The materials selected for the **Poojari Bot** were chosen based on their strength, durability, weight, cost, and suitability for the intended application. **Mild steel** is used for structural and load-bearing components such as screws, clamps, and support members because it provides high mechanical strength, good wear resistance, and reliable performance under repeated operation while remaining economical and easy to manufacture.

**Acrylic** is used for components such as the flower storage chamber and slider assemblies due to its lightweight nature, corrosion resistance, transparency, and ease of fabrication. Its low weight reduces the load on the actuating motors and allows easy visual inspection of stored materials.

Moving parts such as the crank, rotating disc, and slider are manufactured using **PLA or similar engineering plastics**, which offer an excellent balance of low weight, sufficient mechanical strength, and compatibility with 3D printing for rapid prototyping and cost-effective production.

The **Deepa (lamp) holder** is made from **stainless steel** because it can withstand elevated temperatures, resists corrosion, and ensures safe operation when exposed to heat from the lamp. The **Prasad container** uses **food-grade plastic**, ensuring hygienic storage and dispensing while remaining lightweight, durable, and easy to clean.

Overall, the selected materials provide a combination of structural integrity, operational reliability, safety, manufacturability, and cost-effectiveness, making them well suited for the functional requirements of the automated pooja system.