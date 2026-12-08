# UAE Corporate Laptop Camera Removal Checklist

A practical technical and compliance checklist for IT teams, site security officers, and technicians preparing laptops for camera-restricted facilities in the UAE (oil & gas, defense, banking, aviation, healthcare, and government sites).

For professional same-day hardware modification and documentation in Dubai, see [Physical Laptop Camera Removal (Dubai)](https://brainenergy.ae/laptop-camera-removal-dubai.html) and [Brain Energy Hardware Services](https://brainenergy.ae/services.html).

## 1. Pre-Modification & Asset Governance
- [ ] Confirm site security specification (camera-only removal vs. camera + microphone removal).
- [ ] Record device make, model, serial number, and corporate asset tag.
- [ ] Verify whether the laptop is under active OEM warranty and document client sign-off.
- [ ] Power down the OS completely (avoid sleep/hibernation), unplug AC power, and disconnect the internal battery before touching display cables.

## 2. Display Assembly & Module Inspection
- [ ] Use ESD protection and non-marring pry tools to release the display bezel clips/adhesive without stressing the LCD panel.
- [ ] Inspect whether the webcam shares a combined PCB or flex harness with:
  - Integrated array microphones
  - IR / Windows Hello facial recognition sensors
  - Ambient light sensor or Hall-effect lid-close sensor
- [ ] Confirm whether removing the camera module requires preserving the lid-close magnet or Wi-Fi/WWAN antenna routing.

## 3. Physical Removal & Isolation
- [ ] Physically remove the camera module (and microphone if specified by site policy) or disconnect the dedicated camera sub-harness cleanly.
- [ ] Tape and insulate any exposed connector ends or pads with non-conductive Kapton tape to prevent shorts against the LCD back cover.
- [ ] Verify no loose screws, adhesive residue, or pinched antenna/eDP cables remain inside the bezel cavity.

## 4. Reassembly & Post-Removal Verification
- [ ] Reconnect the internal battery, reassemble the display bezel evenly, and test display hinges and lid-close sleep behavior.
- [ ] Boot into BIOS/UEFI and disable the integrated camera device option (if exposed in firmware) as a secondary safeguard.
- [ ] Boot into the OS and confirm zero imaging/camera devices appear in Device Manager (`Imaging devices` / `Cameras`), `lsusb`, or `system_profiler SPCameraDataType`.
- [ ] Verify LCD backlight, brightness controls, Wi-Fi/Bluetooth reception, and microphone (if retained) all operate normally.
- [ ] Attach tamper-evident asset seal or issue a serial-numbered **Camera Removal Compliance Certificate** for UAE facility gate inspection.

---
Maintained by **Brain Energy Computers Trading LLC** — [brainenergy.ae](https://brainenergy.ae/)
