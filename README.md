# ESP32 Power Management Board

Custom KiCad hardware design for an ESP32 power management system featuring Li-Po battery charging, USB-C input, and low-dropout 3.3V regulation.

## Highlights
- **Battery Charging & Power Path**: Built around the Microchip **MCP73871** standalone Li-Ion/Li-Po charge management IC with system power path management.
- **Power Delivery**: USB-C input (`SS-52400-002`) and 2-pin JST battery connector (`B2B-PH-SM4-TB`).
- **Voltage Regulation**: Onboard **LM1117** 3.3V LDO for stable ESP32 power.
- **Status Indicators**: Dedicated status LEDs for charge state and power monitoring.
- **Self-Contained Libraries**: Includes project-specific symbol (`Libraries/Symbols/`) and footprint (`Project_Library.pretty/`) definitions for easy portability.

## Project Structure
```
esp32_project/
├── esp32_proj.kicad_pro    # KiCad project configuration
├── esp32_proj.kicad_sch    # Main schematic diagram
├── esp32_proj.kicad_pcb    # PCB layout
├── Libraries/              # Custom symbol and 3D model assets
└── Project_Library.pretty/ # Custom footprint footprints
```

## Opening in KiCad
Designed with **KiCad 7+**. Open `esp32_proj.kicad_pro` directly in KiCad to view or edit the schematic and PCB layout.
