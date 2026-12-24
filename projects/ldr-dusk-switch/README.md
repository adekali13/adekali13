# LDR Dusk-to-Dawn Switch | Analog Electronics & PCB Design

An analog light-controlled relay switch developed in Proteus as an academic electronics and PCB design project. The objective is to detect a reduction in ambient light, compare it with an adjustable threshold, and switch a relay output. No microcontroller or firmware is required.

**Tools:** Proteus ISIS / ARES · Schematic capture · PCB layout · 3D visualization · Through-hole prototyping

<p align="center">
  <img src="images/pcb-3d-view.webp" width="720" alt="Original 3D PCB design for the light-controlled relay board">
</p>

## System architecture

```mermaid
flowchart LR
    A[LDR light sensor] --> B[Voltage divider and RC conditioning]
    B --> C[Op-amp threshold detector]
    D[Adjustable reference] --> C
    C --> E[BC547 relay driver]
    E --> F[Relay output and status LED]
```

### Operating principle

- **Power:** D1 (1N4007) is in series with the DC input. C1 (470 µF) and C2 (100 nF) provide supply filtering and local decoupling.
- **Light sensing:** R1 (150 kΩ), the LDR and R2 (15 kΩ) form the light-dependent divider. The LDR's resistance increases with darkness, increasing the divider voltage in this topology.
- **Signal conditioning:** R3 (47 kΩ), D2 (1N4007), R4 (330 kΩ) and C3 (100 µF) condition the detected voltage. The charge and discharge paths differ; the threshold response is not instantaneous.
- **Threshold:** RV1 (100 kΩ) establishes the adjustable reference for the inverting input. The LM324 or UA741 is used as an open-loop voltage threshold detector, depending on the revision.
- **Output:** Q1 (BC547), driven through R5 (15 kΩ), switches the relay coil on the low side. D3 (1N4148) is placed across the coil for inductive transient suppression. R6 (1 kΩ) and D4 indicate the driven output state.

The independent schematic revisions label RL1 as a 12 V relay; the prototype photo appears to show a 5 V DC coil. The actual assembled supply, relay and op-amp part numbers must be confirmed before operating or reproducing the board. Relay contacts are intentionally not specified as normally open or normally closed for a particular application.

## PCB design and physical prototype

<p align="center">
  <img src="images/assembled-prototype.webp" width="420" alt="Photograph of the original assembled through-hole prototype">
</p>

The supplied images document an assembled through-hole prototype and the 3D PCB design. The component-placement drawing shows a nominal board outline of approximately 80 × 40 mm. Copper artwork and placement drawings are included alongside the editable Proteus project files. The PCB exports are documentation, not a verified Gerber fabrication package.

| Design artifact | File |
|---|---|
| LM324 schematic, layout, placement and 3D view | [Design package (PDF)](docs/lm324-design-package.pdf) |
| UA741 schematic | [Schematic (PDF)](docs/ua741-schematic.pdf) |
| UA741 copper artwork | [PCB copper (PDF)](docs/ua741-pcb-copper.pdf) |
| UA741 placement | [Component placement (PDF)](docs/ua741-component-placement.pdf) |
| Mirrored placement | [Mirrored placement (PDF)](docs/ua741-mirrored-placement.pdf) |
| UA741 3D model export | [3D view (PDF)](docs/ua741-3d-view.pdf) |
| Schematic parts list | [BOM (CSV)](BOM.csv) |

## Editable design files

Open the project files in a compatible version of Proteus (the archived project metadata indicates release 8.15). The original design files are preserved; filenames have been normalized for this portfolio.

- [LM324 project](proteus/lm324-dusk-switch.pdsprj) — schematic and PCB layout.
- [Modified UA741 project](proteus/ua741-modified-dusk-switch.pdsprj) — schematic and PCB layout.
- [Initial UA741 project](proteus/ua741-initial-schematic.pdsprj) — earlier schematic without a PCB layout in the archive.

The archive's local workspace settings and automatic backups are omitted to avoid clutter.

## Design review and validation status

This project demonstrates analog sensing, threshold detection, component selection, relay driving, PCB routing, and physical assembly. The source files and photographs have been reviewed, but no new simulation or physical electrical tests were performed for this portfolio publication. No measured lux threshold, switching time, power consumption or certification is claimed.

Potential next steps:

1. Verify the assembled relay coil voltage, current and op-amp marking against the selected schematic revision.
2. Check the op-amp input common-mode range and output swing for the actual single-ended supply. The UA741 is not rail-to-rail.
3. Verify relay-driver base current and transistor saturation, the flyback-diode rating and LED current.
4. Measure turn-on and turn-off thresholds, transient response, and switching stability near dusk. Consider explicit hysteresis if required.
5. Re-run schematic/PCB checks and verify actual copper clearances and component footprints before any new fabrication.

This is an educational low-voltage DC prototype. The design has not been validated or certified for connection to mains voltage. Do not connect it to mains.

### Component reference

- [TI LM324 product information](https://www.ti.com/product/LM324)
- [TI UA741 product information](https://www.ti.com/product/UA741)
- [onsemi BC547 family datasheet](https://www.onsemi.com/download/data-sheet/pdf/bc550-d.pdf)

## Credits

Academic project by Aymen Dekali. The supplied component-placement and 3D drawings also credit S. Abdelouhab; that attribution is retained. Individual contributions and any redistribution license have not been independently verified. The project files, documents and photographs are presented as supplied for portfolio documentation.
