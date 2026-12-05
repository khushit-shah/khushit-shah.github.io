---
company: "Nutanix"
role: "Member of Technical Staff 2"
dateStart: "06/01/2025"
dateEnd: "Present"
---

On the AHV host team, I work on CPU virtualization, interrupt handling, and host enablement across Arm64 and x86.

- Designed hierarchical named Arm64 vCPU models for QEMU/KVM. The [upstream RFC](https://www.mail-archive.com/qemu-devel%40nongnu.org/msg1228182.html) proposes a stable guest-visible CPU contract and QMP introspection for management stacks.
- Co-presented the Arm64 live migration work at [KVM Forum 2026](https://pretalx.com/kvm-forum-2026/talk/ATSSVN/) with Sandesh Singh Patel.
- Root-caused and [fixed x2APIC EOI broadcast suppression](https://github.com/torvalds/linux/commit/6517dfbcc918f970a928d9dc17586904bac06893) for split interrupt controllers in upstream Linux KVM.
- Worked on virtualization enablement for Intel and AMD server platforms, including CPU feature support, validation, and performance evaluation.
