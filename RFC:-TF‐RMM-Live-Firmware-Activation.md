# Introduction

[**Live Firmware Activation (LFA)**](https://developer.arm.com/documentation/den0147/latest/) is a mechanism that enables firmware components to be updated or replaced while the system remains operational. It allows a new firmware image to be loaded, verified, and activated without requiring a full platform reset or loss of service.

In the context of TF‑RMM, LFA provides a *hitless update* capability: the new RMM image can be brought online alongside the currently running instance, with migration of global runtime state, and seamlessly take over control. This improves system availability and enables secure maintenance in long‑running environments such as cloud platforms.

An overview of TF-RMM MMU setup can be found [here](https://tf-rmm.readthedocs.io/en/latest/design/memory-management.html). This reference describes both the High‑VA and Low‑VA regions used in RMM’s Stage‑1 address space. The present document focuses specifically on the Low‑VA region, as it is the portion relevant to LFA, dynamic mappings, and global‑state migration.

Most Realm-specific information lives in memory delegated from NS. All global state that must persist for LFA needs explicit tracking and handover. This was the initial design and is covered in this session on 12/Jun/2025 : https://github.com/TF-RMM/tf-rmm/wiki/TFA-Tech-Forum-Presentations

The need to dynamically map and unmap donated memory for RMM system objects changed the design landscape — RMM must be able to map and unmap arbitrary PAs at runtime, and new RMM instances must be able to reuse mappings created by previous instances.

This design assumes that EL3 has an SMC service to reserve memory for RMM from pre-determined carveout and also the capability to pass activation token from old RMM to new LFA RMM.

## 1. Goals of the design

The primary goal of the design is to support LFA. However, with upcoming features in RMM—such as support for dynamic VA mappings and the need to migrate this information to a new LFA instance—we also need to make RMM MMU setup less dependent on platform configuration options. These are the secondary goals we had in mind:

- Make the Low-VA mappings self‑contained within lib/xlat (rather than platform code) and capable of supporting dynamic mappings for runtime‑allocated buffers.

- Provide safe and precise runtime mapping and unmapping at L3 granularity using a page table structure created at boot, thereby avoiding structural modifications at runtime.

- Support stitching prebuilt child tables (for the dynamic VA region) into the parent static table so that dynamic tables can be independently managed and migrated to the new RMM during LFA.

- Allow walking S1 tables when PA≠VA after tables have been remapped into the dynamic VA region and the MMU is enabled.

- Provide a simple VA allocator to assign virtual addresses for physical pages at runtime.

- Provide a framework for allocating and managing global runtime data. These data structures must be version‑controlled, migrate across LFA transitions, and reside outside the RMM image so that the updated RMM instance can reuse them.

- Ensure that allocations requiring EL3 reserved memory are completed at boot to prevent runtime nondeterminism, with a well-defined and deterministic allocation order.

## 2. Architecture Overview of Low VA and LFA handover

RMM divides the Stage 1 Low-VA space into two categories:

- Static Low-VA (immutable after boot; recreated on LFA)
- Dynamic Low-VA (persistent across LFA and reused by the new instance)

Dynamic mappings must reside in a dedicated VA region and remain stable across LFA instances, as pointer compatibility depends on it. Structuring the Low-VA space as two separate table sets allows the static portion to be re-initialized cleanly, without disrupting dynamic mappings. This is a side-effect of the xlat lib design wherein it assumes a contiguous pool of memory for the tables for VA region.

Note that the 2 tables are stitched together at boot time prior to MMU enable.

The exact orchestration (image load, token hand-off) of LFA is platform/EL3 specific. As noted earlier, Realm specific data does not require hand-off during LFA. Only the internal global data and Stage 1 dynamic mappings must be handed over to the new RMM instance.

The following describes what the RMM side guarantees and expects for LFA :

**1. Old RMM allocates & initializes global state**

- Static Low-VA Stage 1 tables are reserved from EL3 and initialized; dynamic Low-VA tables for the VA pool are reserved from EL3, initialized and stitched to the Static low VA.

- ``glob_data`` component reserves memory for various global data and allocates VA from the VA pool. Creates the ``glob_data`` structure and arranges for migration of its descriptor to the next RMM instance via EL3.

**2. New image is brought up**

- The new RMM receives the ``glob_data`` from EL3 which allows it to locate previous Stage 1 Low VA tables and glob_data. The static and dynamic xlat info is passed separately so that the new RMM can reinitialize the Static Low VA and reuse the dynamic Low VA.

The exact orchestration (image load, token hand‑off) is platform/EL3 specific. The following describes what the RMM side guarantees and expects:

### 2.1. Static Low‑VA xlat Layer

Static Low-VA contains:
- RMM code, RO, RW, and application sections
- The shared buffer
- Identity mappings used during bootstrap and for platform I/O regions

Characteristics:
- Tables are created once at boot.
- PA == VA for bootstrap identity regions.
- Static tables are not accessible after the MMU is enabled, preventing modification.
- Each LFA instance reconstructs its own static Low-VA tables.

Previously, platforms handcrafted Low‑VA contexts and static tables. With LFA, the system requires:
- Consistent tracking of both static and dynamic tables, including support for migration between RMM instances.
- Clear invariants that allow an LFA‑updated RMM instance to safely perform limited runtime table adjustments and reuse structures across multiple activations.

To meet these needs, Low‑VA region definitions, context construction, and MMU programming have been moved out of platform code and into the common xlat layer. Additionally, Level‑1 block mappings are created for the Dynamic VA range. This facilitates stitching of dynamic tables as described later.

In the FVP reference setup, the RMM is loaded by the EL3 boot loader at address 0xFDC0_0000. The resulting memory map when the static Low‑VA region is initialized is:

```text
Static Low VA (simplified)

0x4000_0000 ────────────────────────────────
             RMM_VA_POOL (1 GiB)
0xFDC0_0000 ────────────────────────────────
             RMM_APP (RO)
             RMM_CODE (X|R)
             RMM_RO   (RO)
             RMM_RW   (RW)
             [GUARD PAGE]
             SHARED BUFFER (RW)
0xFDF0_0000 ────────────────────────────────
```

The Dynamic VA range (RMM_VA_POOL) is created as a Level‑1 block entry in the static Low‑VA translation tables. Importantly, the static Low‑VA tables themselves are not mapped into the VA space. Once the MMU is enabled, the RMM can no longer access or modify these tables. This provides a security benefit: executable and other critical image sections cannot be remapped after boot.

### 2.2. Dynamic Low‑VA xlat Layer

Dynamic Low-VA provides runtime mappings for:
- NS-delegated memory RMM internal objects (eg: granule memory).
- EL3 reserved memory for RMM internal objects (eg: `glob_data` structure).

Key constraints:
- The Dynamic VA for allocated objects should remain identical across all LFA instances
- Tables must be preserved and passed to the new image
- Only L3 entries modified at runtime
- No new tables created dynamically

The tables for Dynamic Low-VA range is reserved from EL3 at boot. Boot will fail if sufficient tables cannot be reserved from EL3  - this avoids runtime nondeterminism.

Dynamic mappings must live in a contained VA range and be added/removed without disturbing the rest of the xlat table structure.

Xlat table library now adds support for creating partial tree and stitching the partial tree to the parent tree at runtime. 

The dynamic Low-VA tables are created as a partial page‑table hierarchy (starting at L1) only for the VA‑pool range. Afterwards, the dynamic table is then "stitched" into the static Low-VA table at the pre-determined L1 block entries so the combined tree covers the whole Low‑VA region. Building only the partial tree (starting at L1) lets us stitch into the static tree at the corresponding entry.

A fix‑up path reuses dynamic tables during LFA so that mappings persist across updates.

The resulting memory map for the FVP configuration after the dynamic tables are stitched to the static low VA is as follows:

```text

Low VA after dynamic VA tables are stitched up (simplified)

0x4000_0000 ────────────────────────────────
             RMM_VA_POOL (1 GiB)
                 └─ Dynamic Low-VA tables (L2 and L3)
0xFDC0_0000 ────────────────────────────────
             RMM_APP (RO)
             RMM_CODE (X|R)
             RMM_RO   (RO)
             RMM_RW   (RW)
             [GUARD PAGE]
             SHARED BUFFER (RW)
0xFDF0_0000 ────────────────────────────────

```

> Future enhancement : Dynamic Low-VA tables can be unmapped as default and be mapped only on demand on a per-CPU basis.

## 3. Enhancements to Xlat library 

### 3.1. Partial-table support (Low-VA only)

The xlat library logic now supports building only a sub‑tree (e.g., an L1 tree covering the VA pool), instead of always building the entire Low-VA region.

### 3.2. Table Stitching Support

New API: `xlat_stitch_tables_l1(parent, child, base, size)`

This function:
- Validates alignment and L1 boundary
- Connects dynamic subtree into static root
- Must run before MMU enable

### 3.3. Runtime Mapping API

`xlat_map_l3_region()` and `xlat_unmap_l3_region()`

Properties:
- L3-only modifications. This avoids creation of tables at runtime.
- Require target descriptors to be TRANSIENT. The Dynamic VA range is initialized as TRANSIENT.
- Perform local TLBI for modified VA range
- No table allocations at runtime.

### 3.4. Walking Tables when MMU is Enabled

Dynamic tables are remapped inside the dynamic VA pool. The walker now requires PA↔VA delta (tbls_va_to_pa_diff).

> This can be removed if tables are mapped using slot-buffer mechanism at runtime.

### 3.5. Table Count Estimation

The estimator computes required L2/L3 tables based on region layout. Runtime reservation from EL3 must guarantee:
- Enough tables for both initial cold boot
- Sufficient margin for the new LFA instance (+5 tables). This is done because the Static Low VA tables depends on PA at which the RMM runs. The LFA RMM may need more tables due to its different runtime address.

## 4. VA allocator

The VA allocator manages the dynamic Low-VA pool. It is a fixed-range, bitmap-based allocator that hands out virtual address ranges (VA only) in GRANULE_SIZE units (4 KiB today). The VA ranges are then paired with EL3-reserved/NS allocated physical memory and mapped at L3 granularity by the xlat helpers. It deliberately does not perform the mapping itself; it only assigns the address space. Concurrency is left to the caller (“Assumes that the caller will manage mutual exclusion if required”).

The algorithm used is a simple first-fit scan over a bitmap; O(N) in number of granules in the request window. The bitmap scheme was chosen because it enables the RMM to consistently track reservations and non-secure (NS) RMM object without needing additional memory tracking data structures and complex schemes to manage them.

### 4.1. Bootstrap of allocator

The allocator is brought up in `glob_data_init()` 

1. Compute bitmap size (1 GiB pool → 8 pages).
2. Reserve memory for the bitmap and map it into the Dynamic Low‑VA region.
3. Initialize allocator across the reduced VA window (excluding bitmap and table space). This avoids bootstrap dependency cycles.

The bitmap details are persisted into the `glob_data` structure so that the LFA updated RMM can retrieve this.

### 4.2. Future enhancements to Allocator

There has been feedback that the allocator can use the software bits in the low VA tables to keep track of allocations. This can be taken up as a future enhancement and avoids allocating extra pages for the bitmap.

## 5. Glob data Module

`glob_data` centralizes global runtime state that must survive a live‑firmware‑activate (LFA) handover. It owns the global data like `Low‑VA configuration` , `VA allocator config` and its bitmap, backing store for `granules[]` and `dev_granules[]` so that it can be transferred to the next RMM instance. It stores physical/virtual addressing triples (PA/VA/size) for all of the above, so that a newly activated RMM can immediately reuse them.

The `glob_data` provides helper functions for rest of RMM to get access to the information. It performs all the memory reservations and VA space allocations at init time so that there is no runtime non-determinism. 

The `glob_data_init()` function supports two paths:

* A fresh bootstrap path wherein there are no prior allocations
* A reuse path in case of LFA.

## 6. Compatibility mode

Some platforms or development environments may run older EL3 firmware that does not yet implement SMC_RMM_RESERVE_MEMORY. To keep RMM functional on those systems, RMM includes a compile‑time fallback that redirects the reservation request to a platform‑provided callback instead of issuing the SMC. This is controlled by the build flag `RMM_EL3_COMPAT_RESERVE_MEM`. If `RMM_EL3_COMPAT_RESERVE_MEM` is defined, `rmm_el3_ifc_reserve_memory()` calls compat_reserve_memory() rather than making the SMC.

The callers like `glob_data` don’t need to care whether the request goes to EL3 or the compat path—they always call rmm_el3_ifc_reserve_memory() and then map the returned PA into the dynamic Low‑VA context. The compat reservation path lets the same code run on platforms that don’t yet expose SMC_RMM_RESERVE_MEMORY, by delegating to a platform callback that carves from a pre‑reserved window.

## 7. TF-RMM LFA Code changes

Patches are available for review at: https://review.trustedfirmware.org/q/topic:%22rmm-lfa%22 . The tree also includes Shrinkwrap overlay to test LFA using TFTF (TFTF Test is pending merge).

A branch can also be found here : https://review.trustedfirmware.org/plugins/gitiles/TF-RMM/tf-rmm/+/refs/heads/topics/rmm-lfa

