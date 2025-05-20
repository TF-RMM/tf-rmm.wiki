## Scrub When FEAT_MEC is Present

### Transition Steps

| Step | Transition                            | RMM Action                                       | Comments                               |
|------|----------------------------------------|--------------------------------------------------|----------------------------------------|
| 1    | NS PAS → Delegated                     | No action needed                                 | DCCI PoPA will take care of cache      |
| 2    | Realm/RMM state → Delegated            | Perform DCZVA + DCCI PoE using Realm/RMM MECID |                                        |
| 3    | Delegated → Assigned to another Realm | No action needed                                 |                                        |
| 4    | Delegated → Undelegated               | No action needed                                 | DCCI PoPA will take care of cache      |

### RMM Internal Granule Usage

- *For internal use (e.g., RD, REC):*  
  Zero it using the *RMM MECID*

- *For S2 tables:*  
  Zero/init using the *Realm MECID*

---

## Scrub When FEAT_MEC is Absent

### Transition Steps

| Step | Transition                            | RMM Action | Comments         |
|------|----------------------------------------|------------|------------------|
| 1    | NS PAS → Delegated                     | DCZVA    |                  |
| 2    | Realm/RMM state → Delegated            | DCZVA    |                  |
| 3    | Delegated → Assigned to another Realm | No action needed |           |
| 4    | Delegated → Undelegated               | No action needed |           |

### RMM Internal Granule Usage

- *For internal use (e.g., RD, REC):*  
  No action needed

- *For S2 tables:*  
  No action needed