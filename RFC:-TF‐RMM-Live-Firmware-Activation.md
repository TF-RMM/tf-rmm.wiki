
<div style="border-left: 4px solid #f39c12; padding: 0.5em; background: #fff8e1;">
  <strong>Note:</strong> This page is under construction
</div>


# Introduction

[Live Firmware Activation (LFA)](https://developer.arm.com/documentation/den0147/latest/) is a mechanism that enables firmware components to be updated or replaced while the system remains operational. It allows a new firmware image to be loaded, verified, and activated without requiring a full platform reset or loss of service.

In the context of TF‑RMM, LFA provides a hitless update capability: the new RMM image can be brought online alongside the currently running instance, with migration of global runtime state, and seamlessly take over control. This improves system availability and enables secure maintenance in long‑running environments such as cloud or virtualization platforms.

The exact orchestration (image load, token hand‑off) is platform/EL3 specific. Below is what the RMM expects.

Old RMM allocates & initializes global state

glob_data reserves a VA block in the VA pool and arranges for migration of its descriptor to the next instance.

Static Low‑VA tables are present; dynamic Low‑VA tables for the pool are built and remapped inside the pool. 


New image is brought up (hitless path)

Platform passes a token into plat_setup() / rmm_main() which allows the new image to locate previous xlat_low_va_info and glob_data.

xlat_low_va_setup(..., prev_va_info) validates and reuses the old static tables (and, if compatible, the dynamic tables) instead of re‑allocating; otherwise it reserves memory from EL3 and builds fresh ones.

xlat_low_va_mmu_cfg() programs the Low‑VA MMU settings for the new image instance. 


Dynamic mappings during/after handover

The new RMM can xlat_map_l3_region() buffers (e.g., staging copy areas, metadata) inside the pool while running, then later xlat_unmap_l3_region() and reclaim.

All operations are L3‑granular and issue ISH TLBI range invalidation with proper barriers. 

Stitching invariant

The static Low‑VA tree remains authoritative at L0/L1. The dynamic L1 that covers the pool is stitched into the static L1 once and reused thereafter across instances (subject to compatibility checks: base‑level=1, pool base/size match)