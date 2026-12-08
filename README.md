<img width="900" height="680" alt="89933376ae7db209b3286a0f24c6b9522b90495ff27828aa9538357c3c844c19" src="https://github.com/user-attachments/assets/c2f08da1-7de3-43ab-904a-8939b3453b94" />
<div align="center">

# Passive Thermal Mitigation: Exterior Window Awnings
**Building Envelope Retrofit for Extreme Heatwave Resilience | Team L2B-B6**

![Course](https://img.shields.io/badge/UBCO-APSC_169-334155?style=for-the-badge)
![CAD](https://img.shields.io/badge/SOLIDWORKS-2026-D97706?style=for-the-badge&logo=dassaultsystemes&logoColor=white)
![Focus](https://img.shields.io/badge/Domain-Passive_Cooling-334155?style=for-the-badge)
![Status](https://img.shields.io/badge/Prototype-Hybrid_CAD_%2B_Validation-D97706?style=for-the-badge)

</div>

---

## Executive Summary (Non-Technical Overview)

> **The Problem:** Extreme summer heatwaves drive indoor building temperatures to unsafe levels, overloading air conditioning systems and campus energy grids.  
> **The Solution:** A passive, low-maintenance exterior window awning system that blocks direct solar radiation *before* it penetrates glass facades—lowering indoor heat buildup without consuming electricity.

---

## Design Evolution & Iterative Process

Rather than jumping straight to fabrication, we iterated through systems scoping and prototyping strategies to balance physical accuracy against resource constraints:

```mermaid
flowchart LR
    A["1. Systems Scoping<br/>Isolated indoor thermal load<br/>from outdoor pedestrian heat via CLD"] --> B["2. Physical-Only<br/>Rejected: High material &<br/>fabrication overhead"]
    B --> C["3. Virtual-Only<br/>Rejected: Lacked physical<br/>boundary validation"]
    C --> D["4. Hybrid Workflow<br/>SOLIDWORKS 2026 Solar Sim<br/>+ Targeted Physical Validation"]

    style A fill:#334155,stroke:#1e293b,color:#f8fafc
    style B fill:#475569,stroke:#1e293b,color:#f8fafc
    style C fill:#475569,stroke:#1e293b,color:#f8fafc
    style D fill:#d97706,stroke:#92400e,color:#ffffff
```

* **Scope Refinement:** Used a Causal Loop Diagram (CLD) to decouple indoor building envelope heat retention from outdoor pedestrian-level heat, keeping the design tightly bound to fenestration shading.
* **Geometry & Material Convergence:** Iterated awning slope angles to maximize peak afternoon solar blockage and selected **metal/louver assemblies** over fabric to meet institutional lifecycle requirements.

---

## Engineering Trade-Off Analysis

Evaluated passive building envelope retrofits for UBCO campus structures under **34–37°C** extreme heat events:

| Engineering Parameter | Exterior Window Awnings (Selected) | Reflective Roofing Membranes |
| :--- | :--- | :--- |
| **Service Lifespan** | **15–20 yrs** (metal/louver) · 5–10 yrs (fabric) | 15–20 yrs (+5–10 yrs with recoating) |
| **Maintenance Profile** | Minimal periodic inspection | Periodic washing & surface recoating |
| **Est. Install Cost** | **$300–$800 / unit** | High (full-roof surface area) |
| **Peak Heat Limit (34–37°C)** | Cuts direct solar gain; requires supplemental cooling at peak extremes | Reduces roof heat transfer; minimal impact on window/wall solar gain |

---

## Visual Documentation & Prototypes

<!-- Replace image paths below with your actual files inside an /assets folder -->

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/cld_thermal_system.png" alt="UBCO Thermal Causal Loop Diagram" width="100%"/>
      <br/>
      <sub><b>Fig 1. Systems Boundary (CLD):</b> Feedback loops mapping solar load, indoor heat retention, and cooling demand to pinpoint passive shading interventions.</sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/solidworks_solar_sim.gif" alt="SOLIDWORKS 2026 Solar Radiation Simulation" width="100%"/>
      <br/>
      <sub><b>Fig 2. CAD & Solar Simulation:</b> Iterative awning slope geometry in SOLIDWORKS Design 2026 evaluating direct solar radiation blockage at peak afternoon angles.<img width="900" height="680" alt="89933376ae7db209b3286a0f24c6b9522b90495ff27828aa9538357c3c844c19" src="https://github.com/user-attachments/assets/9c7bc0f5-1e6d-4a61-b713-5e11991420d3" />
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <img src="./assets/lifecycle_cost_chart.png" alt="Lifecycle Cost vs Durability Comparison" width="75%"/>
      <br/>
      <sub><b>Fig 3. Lifecycle Trade-Off Matrix:</b> Cost and durability benchmark justifying metal/louver awnings over fabric variants and full-roof coatings.</sub>
    </td>
  </tr>
</table>

---

## Key Outcomes & Contributions

* **Systems Analysis:** Modeled building thermal dynamics and defined quantitative requirements grounded in peer-reviewed building science literature.
* **CAD & Simulation:** Built parametric awning geometries and ran solar radiation workflows in **SOLIDWORKS Design 2026**.
* **Engineering Feasibility:** Established realistic performance ceilings—documenting that while passive shading significantly reduces baseline thermal load, hybrid integration with active cooling remains necessary during 35°C+ heat domes.

---

<div align="center">

[![Personal Reflection](https://img.shields.io/badge/View_Personal_Reflection_Page-334155?style=for-the-badge&logo=youtube&logoColor=D97706)](./REFLECTION.md)

</div>

