# This is a work in progress.

# RAS Primer

[RAS Overview](https://developer.arm.com/documentation/107790/latest/)  
[RAS Software Guide](https://developer.arm.com/documentation/109579/100?lang=en)  

RAS terminology used later in the document can be found in the above 2 guides.

# Terminology

This document extends RAS handling to cover Realm world and it is necessary to expand the definition of some of the terms.

The term **firmware** is used to signify all components in firmware ownership and includes EL3, RMM, and all of Secure world.
The term **kernel** is used to signify the software entity responsible for overall management of system resources and in charge of scheduling VMs (including Realms). It runs in the NS world and manages RAS errors for VMs. This term is interchangeably used with the term **NS Host**.

There are 2 models to RAS Error handling. **Firmware first handling** is used to denote the case when the firmware is the first entity to handle the error and the firmware may choose to notify the kernel for further handling of the same. The handler in firmware can be any entity in the firmware domain.

**Kernel first handling** is used to denote the case when NS Host is the first entity to handle the error. It does not mean that the error from Hardware is routed directly to kernel in all cases. The error may get routed through several different entities before reaching the kernel but those entities behave as passthroughs. The kernel gets to see the raw error syndrome from hardware and this means kernel needs to have direct access to all error information (the error nodes), have ability to decode the error and make decision on the corrective action.  There can be multiple entities which behaves as pass though before NS Host is notified.

***
