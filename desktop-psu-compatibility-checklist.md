# Desktop & Workstation PSU Compatibility Checklist

A pre-replacement compatibility checklist for standard ATX desktops and OEM corporate workstations (Dell, HP, Lenovo) to prevent connector mismatches, under-wattage shutdowns, and motherboard damage.

For same-day OEM and ATX power supply replacements in Dubai, see [Desktop PSU Replacement (Dubai)](https://brainenergy.ae/desktop-power-supply-dubai.html) and [Brain Energy Parts Catalog](https://brainenergy.ae/).

## 1. Form Factor & Physical Dimensions
- [ ] Identify chassis form factor: **ATX**, **SFX / SFX-L**, **TFX**, **Flex ATX**, or OEM proprietary SFF/MT enclosure.
- [ ] Measure maximum PSU length inside the chassis (especially in compact cases or systems with front drive cages/long GPUs).
- [ ] Verify mounting screw pattern and fan intake orientation (bottom-filtered vs. rear/side exhaust).

## 2. Motherboard & Proprietary OEM Pinouts
- [ ] Confirm whether the motherboard uses standard **24-pin ATX** or an OEM proprietary power pinout (common in Dell OptiPlex/Precision, HP ProDesk/EliteDesk/Z-Series, and Lenovo ThinkCentre/ThinkStation 6-pin, 8-pin, 10-pin, or ATX12VO boards).
- [ ] Verify CPU EPS power connector requirement: single **4-pin**, **8-pin (4+4)**, or dual **8-pin** for high-TDP workstations.
- [ ] **Never reuse modular DC cables** from a different PSU brand or model—pinouts at the PSU side are not standardized and can destroy drives or motherboards instantly.

## 3. Wattage, +12V Rail & GPU Power Connectors
- [ ] Calculate peak system draw (CPU + GPU + drives + PCIe cards) and leave **25–30% headroom** for transient GPU power spikes and thermal derating.
- [ ] Check continuous **+12V rail amperage/wattage** rather than peak label wattage alone.
- [ ] Verify native GPU power cables (**6+2-pin PCIe** or **12VHPWR / 12V-2x6**); avoid SATA-to-PCIe or Molex-to-PCIe adapters on high-draw GPUs.

## 4. Electrical Standards & UAE Operating Conditions
- [ ] Confirm **Active PFC (100–240V, 50/60Hz)** compatibility for UAE `230V / 50Hz` mains power.
- [ ] Prefer **80 PLUS Bronze, Gold, or Platinum** units with OVP, UVP, OCP, OPP, and SCP protections for high ambient heat environments.
- [ ] Pair with a properly rated **UK Type-G (BS 1363)** fused IEC C13/C19 power cord.

## 5. Pre-Install & Post-Install Verification
- [ ] Test the replacement PSU with a dedicated PSU tester (checking `+12V`, `+5V`, `+3.3V`, `5VSB`, and `PG` signal) before connecting to the motherboard.
- [ ] Double-check all motherboard, CPU EPS, GPU, and SATA connectors are fully latched.
- [ ] Verify stable boot, fan spin, and sustained CPU/GPU load stability without unexpected reboots or coil/bearing noise.

---
Maintained by **Brain Energy Computers Trading LLC** — [brainenergy.ae](https://brainenergy.ae/)
