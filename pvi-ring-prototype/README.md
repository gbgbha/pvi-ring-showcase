[Overview](../) · **Ring** · [Imaging](../pvi-imaging/) · [Digital twin](../pvi-s4l/) · [DSP & human study](../pvi-dsp/) · [Machine learning](../pvi-ml/)

# pvi-ring-prototype: the ring

The hardware side of the project: a 3D-printed housing that holds 8 PCB electrodes against the finger. Everything downstream depends on its geometry:

- [pvi-imaging](../pvi-imaging/#meshing) builds one finite-element mesh per ring size from these CAD parameters.
- [pvi-s4l](../pvi-s4l/) places the same electrode layout on a digital twin of the finger.
- [pvi-dsp](../pvi-dsp/#human-study) records 96 subjects with it.

![Ring housing, electrodes and coaxial cabling](_figures/ring_views.png)

## Design

| Part | Design |
|---|---|
| **Housing** | 3D-printed (stereolithography, black resin); 12 mm tall with a 1.2 mm wall; 8 rectangular pockets on the inner wall with 0.05 mm clearance; US sizes 6–15 in half sizes (19 rings) |
| **Electrodes** | 9 × 5 × 1.2 mm FR-4 PCBs with a 4.5 × 4.5 mm ENIG (gold) contact pad and a micro-coaxial connector on the back |
| **Cabling** | 50 Ω micro-coaxial cables, 1 m long, to a Sciospec EIT32 |
| **Tools** | Designed in Autodesk Fusion; fabricated by JLCPCB |

The flat pockets matter later. The ring's cross-section is a circle with 8 flat sides, not a disc, which is why the imaging library [generates its own meshes](../pvi-imaging/#mesh-generation-from-the-ring-geometry) instead of using a standard circular one.

## Electrodes: is bare gold good enough?

**Question:** a conductive-polymer coating (PEDOT:BF₄ on a gold-nanoparticle seed layer) lowers contact impedance, but it adds an electrochemical deposition step and another way for the electrodes to fail. Can plain ENIG PCB pads do the job?

**Tests:**

- Scanning electron microscopy of both surfaces.
- Impedance spectroscopy from 100 Hz to 100 kHz in saline diluted to skin conductivity.
- Cyclic voltammetry (5 cycles, plus 100 accelerated cycles for stability).
- 10 minutes of in vivo bioimpedance with each electrode type, processed into beat ensembles, peak-to-peak distributions and spectra.

![Electrode characterization](_figures/electrode_characterization.png)

| At 50 kHz (the imaging frequency) | ENIG | PEDOT |
|---|---|---|
| Impedance | 13.3 ± 4.3 kΩ | 8.8 ± 1.3 kΩ |
| Charge capacitance | 5.9 ± 3.6 µF | 331.7 ± 576.3 µF |
| In vivo peak-to-peak resistance | 20.7 ± 3.8 mΩ | 11.1 ± 2.2 mΩ |

**Answer:** yes. PEDOT's advantage is mostly at low frequencies. At 50 kHz the two are close, and both record the same pulse morphology (sharp trough, reflected wave, second reflection). The ring uses bare ENIG.

## Folder layout

```
pvi-ring-prototype/
├── _design_specs/   ring geometry notebooks
├── eclab/           impedance spectroscopy and cyclic voltammetry processing
├── _figures/
└── _videos/
```

*The fabrication files (STL, Gerber) stay in the lab repository.*
