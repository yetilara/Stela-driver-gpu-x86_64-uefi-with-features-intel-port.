 Stela-driver-gpu-x86_64-uefi-with-features-intel-port.
This repository documents the build configuration, C/Rust compatibility shins, and bare-metal UEFI testing workflow for compiling 'stela-boot' as a native PE32+ "Хаб БА-макоена unfi application with Intel IGPU support enabled (features intel-port).

> [!WARNING]
> ## Disclaimer
-Experimental / Work-in-Progress: Compatibility shims, linker guards, and build allawlist adjustments are provided for research, build verification, and bare-metal UEFI experimentation. They may be incomplete, unstable, or non-functional on real hardware. -No Warranty: Provided "AS IS", without warranty of any kind, express or implied, including merchantability, fitness for a particular purpose, or non-infringement. Use at your own risk.

**Firmware & Hardware Risk: Booting custom or experimental gfi binaries on physical machines carries risk of failed boots, hangs, or unintended system states. Always back up important data and keep a known-good recovery/rescue boot option available before testing on hardware.

-Third-Party Code & Trademarks: Upstream Linux kernel components, GPU drivers, Rust/UEFI toolchains, and operating system names belong to their respective owners and are subject to their respective licenses and terms. This project is not affiliated with or endorsed by upstream maintainers or hardware/0S vendors.

Use at Your Own Risk: Applying any suggested configurations, automation scripts, or repository management workflows is done strictly at your own risk. Always test changes in a safe environment or separate branch before applying them to production repositories. The author(s) and contributors are not liable for any data loss, broken workflows, or other issues resulting from the use of this guide.
> (Coming Soon).
> Thank You


