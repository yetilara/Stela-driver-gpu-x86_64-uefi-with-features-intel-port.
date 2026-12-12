 Stela-driver-gpu-x86_64-uefi-with-features-intel-port.
This repository documents the build configuration, C/Rust compatibility shins, and bare-metal UEFI testing workflow for compiling 'stela-boot' as a native PE32+ "Хаб БА-макоена unfi application with Intel IGPU support enabled (features intel-port).

> [!WARNING]
> ## Disclaimer
-Experimental / Work-in-Progress: Compatibility shims, linker guards, and build allawlist adjustments are provided for research, build verification, and bare-metal UEFI experimentation. They may be incomplete, unstable, or non-functional on real hardware. -No Warranty: Provided "AS IS", without warranty of any kind, express or implied, including merchantability, fitness for a particular purpose, or non-infringement. Use at your own risk.

**Firmware & Hardware Risk: Booting custom or experimental gfi binaries on physical machines carries risk of failed boots, hangs, or unintended system states. Always back up important data and keep a known-good recovery/rescue boot option available before testing on hardware.
