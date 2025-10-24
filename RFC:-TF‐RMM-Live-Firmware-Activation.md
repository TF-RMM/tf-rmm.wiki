
<div style="border-left: 4px solid #f39c12; padding: 0.5em; background: #fff8e1;">
  <strong>Note:</strong> This page is under construction
</div>


# Introduction

[**Live Firmware Activation (LFA)**](https://developer.arm.com/documentation/den0147/latest/) is a mechanism that enables firmware components to be updated or replaced while the system remains operational. It allows a new firmware image to be loaded, verified, and activated without requiring a full platform reset or loss of service.

In the context of TF‑RMM, LFA provides a *hitless update* capability: the new RMM image can be brought online alongside the currently running instance, with migration of global runtime state, and seamlessly take over control. This improves system availability and enables secure maintenance in long‑running environments such as cloud platforms.

## 1. Goals of the design

The primary goal of the design is to support LFA, but with upcoming features in RMM like Flexible Memory Management and the need to make the RMM less dependent on platform config options, these are the secondary goals we had in mind :

- Make the Low‑VA mappings self‑contained in lib/xlat (not in platform code) and capable of dynamic mappings to accommodate runtime‑allocated buffers.

- Provide safe, precise runtime mapping/unmapping at L3 granularity, with a boot time created page table structure. This avoiding page table structural modifications at runtime.

- Support stitching of prebuilt child tables (for the dynamic VA region) into the static tables, so that the dynamic tables can be independently managed and migrated to the new RMM as part of LFA.

- Allow walking S1 tables when PA≠VA (tables remapped into dynamic VA), needed once tables are placed inside the VA pool and the MMU is on.

- Provide a simple VA allocator to dynamically allocate VA for physical pages at runtime.

- Provide a framework for global data allocation and management. This data structure must be version controlled and must be migrated to the new RMM as part of LFA. Also as part of this, the global data now must be allocated outside the RMM image so that the LFA-updated RMM can reuse it.

- The allocations requiring EL3 reservation should all be done at boot time to avoid runtime non-determinism. Also the allocation order should be well defined in the source flow.

## 2. LFA Execution Flow (high level)

The exact orchestration (image load, token hand‑off) is platform/EL3 specific. Below is what the RMM side guarantees and expects.

### 1. Old RMM allocates & initializes global state

- Static Low‑VA tables are reserved and initialized; dynamic Low‑VA tables for the VA pool are built, remapped inside the pool and stitched to the Static low VA.

- ``glob_data`` component reserves memory for various global data and allocates VA from the VA pool. Creates the ``glob_data`` structures and arranges for migration of its descriptor to the next instance via EL3.

### 2. New image is brought up

- The new RMM receives the ``glob_data`` from EL3 which allows it to locate previous S1 Low VA tables and glob_data. The static and dynamic xlat info is passed separately so that the new RMM can reinitialize the Static Low VA and reuse the dynamic Low VA.

## 3. Architecture

## 3.1 Low‑VA xlat Layer

A new xlat Low‑VA layer is added to ``lib/xlat``, relocating low‑VA region definition, context construction, and MMU programming out of platform code.
Previously, platforms handcrafted Low‑VA contexts and static tables. LFA needs:

* Consistent bookkeeping of static+dynamic tables (and their migration). 

* Also, this allows the new LFA updated RMM to perform runtime table surgery with clear invariants and re-use them across multiple RMM instances.

Hence the move into a uniform Low‑VA layer with robust estimation, construction, and state handover. 

* The main APIs of this layer are `xlat_low_va_setup()`, `xlat_low_va_mmu_cfg()`.

* The layer estimates tables required for the Low VA, reserves memory from EL3, builds the static Low‑VA context (code/ro/rw/shared), and initializes a dynamic VA pool region.

* Uses a fixed VA pool window used for runtime allocations: RMM_VA_POOL_BASE = 0x4000_0000 (1 GiB), RMM_VA_POOL_SIZE = 1 GiB. 

> Feedback: This base and size of VA_POOL be made build-time config or runtime dynamic variable.

### 3.1.1  Static Low‑VA xlat Layer

The low VA static sections that cover the RMM image are adjusted (fixed up) at boot-time as part PIE (Position-Independent Executable) fixup. These sections have a one-to-one mapping between virtual and physical addresses (VA = PA).

In the FVP reference setup, the RMM is loaded by the EL3 boot loader at address 0xFDC0_0000. The resulting memory map for the FVP configuration when the static low VA is initialized is as follows:

```text
Static Low VA (simplified)

0x4000_0000 ────────────────────────────────
             RMM_VA_POOL (1 GiB)
0xFDC0_0000 ────────────────────────────────
             RMM_APP (RO)
             RMM_CODE (X|R)
             RMM_RO   (RO)
             RMM_RW   (RW)
             [GUARD PAGE]
             SHARED BUFFER (RW)
0xFDF0_0000 ────────────────────────────────

```

The RMM_VA_POOL is created as a block mapping at Level 1 of the low VA static xlat table when created. The static low VA tables themselves are not mapped into the VA space. As a result, once the MMU is enabled, RMM cannot access or modify these static low VA tables. This design provides a security advantage — the executable code sections and other image sections of the RMM cannot be remapped after boot.

The tables needed for static low VA is reserved at runtime based on table-count **estimator**. A +5 tables are added to the count to reduce risk of undercount. Also, the LFA-updated RMM uses the same memory for its own static VA region and it may require 1 or 2 additional tables based on its runtime address.

### 3.1.2 Dynamic Low‑VA xlat Layer

Dynamic mappings must live in a contained VA range and be added/removed without disturbing the rest of the xlat table structure. Hence a fixed VA POOL range is used for the dynamic mappings.

Dynamic support creates a partial page‑table hierarchy (starting at L1) only for the VA‑pool range. Those tables themselves are reserved dynamically and the tables are remapped inside the pool. Afterwards, the dynamic table is then "stitched" into the static L1 so the combined tree covers the whole Low‑VA. Building only the partial tree starting at L1 lets us stitch into the static tree at the corresponding entry.

The resulting memory map for the FVP configuration after the dynamic tables are stitched to the static low VA is as follows:

```text
Low VA after dynamic VA space is stitched up (simplified)

0x4000_0000 ────────────────────────────────
             RMM_VA_POOL (1 GiB)
                 ├─ dynamic allocations
                 └─ dynamic xlat tables (top of pool)
0xFDC0_0000 ────────────────────────────────
             RMM_APP (RO)
             RMM_CODE (X|R)
             RMM_RO   (RO)
             RMM_RW   (RW)
             [GUARD PAGE]
             SHARED BUFFER (RW)
0xFDF0_0000 ────────────────────────────────

```

A fix‑up path reuses dynamic tables from the previous RMM during LFA. This means that Dynamic mappings are preserved for the new RMM.

> Feedback : Should be tables for dynamic VA be unmapped as default and be mapped in on a need basis ? Can be done as an enhancement.

### 3.1.3 Enhancements to Xlat library 

**1. Partial‑table support (Low‑VA only)**

`xlat_ctx_cfg_init()` gains a partial_va_base parameter; the cfg logic now supports building only a sub‑tree (e.g., L1 covering the VA pool), rather than always building the entire Low‑VA. 

**2. Table “stitching” at L1**

New helper xlat_stitch_tables_l1(parent_ctx, child_l1, va_start, va_size):

* Validates alignment to L1 block size and that the range lies within a single parent L1.

* Stitches up L1 block entries in the parent to point to the child L2/L3 tables for the VA window, with cache maintenance.

This helper must be used before MMU enable. This is how the dynamic pool L1 tree is stitched into the static Low‑VA tree during boot/LFA.

> Feedback : It is assumed that RMM will not need more than couple GBs as dynamic VA pool even for very large systems and hence all of this logic is fixed to work at Level 1 of xlat table heirarchy.

**3. Mapping / Unmapping at L3 (runtime)**

New public APIs for runtime dynamic mapping :

* `xlat_map_l3_region()` and `xlat_unmap_l3_region()`

Internally they:

* Assert L3 alignment and require the target entries to be marked TRANSIENT beforehand.

* Update L3 descriptors and then perform TLB invalidation for the VA range in the inner‑shareable domain, with the appropriate DSB/ISB completion sequence.

Note that these APIs do not create any new tables at runtime, but rather maps the PA region to an already prepared xlat table structure. Using **TRANSIENT** descriptors designates slots that are safe to fill/clear at L3 during runtime.

Limiting to L3 keeps TLBI VA‑range calls small and fast and avoids collateral churn. 

**4. Walking remapped tables when MMU is on**

Before LFA, Low‑VA tables were 1:1 (PA==VA). Now the dynamic tables are remapped into VA (inside the pool), so the software walker needs a VA↔PA delta:

* `xlat_ctx_tbls` gains `tbls_va_to_pa_diff`.

* New init API `xlat_ctx_init_remapped_tbls()` takes both the tables’ PA base and where those tables are mapped in VA.

* Table walkers dynamically apply remap_table_address(t, diff, mmu_on) to dereference the correct address. This lets xlat_get_llt_from_va() and friends operate safely at runtime with the MMU on.

**5. Table‑count estimation**

`xlat_estimate_num_l3_l2_tables(regions[])` computes the number of L2/L3 tables to reserve up front from EL3 based on sorted, non‑overlapping regions and their granularity. This is needed reserving tables dynamically and also ensuring that there are enough tables for the new LFA updated RMM.

## 3.2 VA allocator

The VA allocator is a fixed‑range, bitmap‑based allocator for the dynamic Low‑VA pool. It hands out virtual address ranges (VA only) in GRANULE_SIZE units (4 KiB today), which are then paired with EL3‑reserved physical memory and mapped in at L3 granularity by the xlat LFA helpers. It deliberately does not perform the mapping itself; it only chooses address space. Concurrency is left to the caller (“Assumes that the caller will manage mutual exclusion if required”).

The algorithm used is a simple first‑fit scan over a bitmap; O(N) in number of granules in the request window. The bitmap scheme was chosen because it enables the RMM to consistently track reservations and non-secure (NS) RMM object allocations without the complexity of maintaining additional tracking data structures or managing memory for them. Although TF-RMM currently does not use free(), this functionality will be required once the flexible memory management scheme becomes part of the RMM specification.

### 3.2.1 Bootstrap of allocator

The allocator is brought up in glob_data_init() with careful sequencing to avoid a chicken‑and‑egg problem (we need a bitmap to allocate VA, but we also need VA to place the bitmap):

1. Compute bitmap size
With a 1 GiB VA pool and 4 KiB granules, we need 8 4K pages for the bitmap.

2. Reserve memory for the bitmap and map at VA pool base into Low VA

3. Initialize the allocator over the full VA window.

4. Mark the bitmap region as used by allocating exactly bitmap size bytes. This should yield the pool base VA, and the code asserts that. 

The VA pool bitmap is persisted into the `glob_data` structure so that the LFA updated RMM can retrieve this.

### 3.2.2 Future enhancements to Allocator

There has been feedback that the allocator can use the software bits in the low VA tables to keep track of allocations. This can be taken up as a future enhancement and avoids allocating extra pages for the bitmap.

## 3.3 Glob data Module

`glob_data` centralizes global runtime state that must survive a live‑firmware‑activate (LFA) handover. It owns the global data like `Low‑VA configuration` , `VA allocator config` and its bitmap, backing store for granules[] and dev_granules[] so that it can be transferred to the next RMM instance. It stores physical/virtual addressing triples (PA/VA/size) for all of the above, so a newly activated RMM can immediately reuse them.

The glob data provides helper functions for rest of RMM to get access to the information. It performs all the memory reservations and VA space allocations at init time so that there is no runtime undeterminism. In future, with runtime Flexible memory management scheme and allocations from NS Host, it is expected that the VA pool size will be large enough to cater the worst case scenario for the platform.

The `glob_data_init()` has to two‑path initialization, one is the fresh bootstrap path wherein there are no prior allocations and the other being the reuse path in case of LFA.

## 3.4 Compatibility mode

Some platforms or development environments may run older EL3 firmware that does not yet implement SMC_RMM_RESERVE_MEMORY. To keep RMM functional on those systems, RMM includes a compile‑time fallback that redirects the reservation request to a platform‑provided callback instead of issuing the SMC. This is controlled by the build flag `RMM_EL3_COMPAT_RESERVE_MEM`. If `RMM_EL3_COMPAT_RESERVE_MEM` is defined, `rmm_el3_ifc_reserve_memory()` calls compat_reserve_memory() rather than making the SMC.

The callers like `glob_data` don’t need to care whether the request goes to EL3 or the compat path—they always call rmm_el3_ifc_reserve_memory() and then map the returned PA into the dynamic Low‑VA context. The compat reservation path lets the same code run on platforms that don’t yet expose SMC_RMM_RESERVE_MEMORY, by delegating to a platform callback that carves from a pre‑reserved window.

## 4. TF-RMM LFA Code changes

Patches are available for review at: https://review.trustedfirmware.org/q/topic:%22rmm-lfa%22 . The tree also includes Shrinkwrap overlay to test LFA using TFTF (TFTF Test is pending merge).

A branch can also be found here : https://review.trustedfirmware.org/plugins/gitiles/TF-RMM/tf-rmm/+/refs/heads/topics/rmm-lfa


