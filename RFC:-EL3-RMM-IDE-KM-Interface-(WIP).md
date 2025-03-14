# Introduction

This document captures the requirements and the design of the programming interface exposed by EL3 to program and manage IDE keys at the PCIe Root Port (RP). The [RME System Architecture document](https://developer.arm.com/documentation/den0129/latest/) defines that an RME-DA RP must implement the defined DVSEC registers and exposes an IDE key programming interface for IDE Key Management (IDE_KM). The current proposal is that RMM directly access the DVSEC registers and do any required programming and EL3 provides an SMC interface for IDE_KM operations.

RMM needs to be know the location of DVSEC and IDE Capabilities of the Root port in PCIe ECAM space in a Secure way from EL3. This can be done by passing this info in the Boot Manifest to RMM as part of PCIe topology info.

<add PCIE topology info here>

## Overall sequence for IDE Stream setup

The following diagram shows the overall sequence for setting up IDE Selective stream for a PCIe device. The below sequence assumes that EL3 implements blocking semantics for the SMC calls. Also note that every communication by RMM to the Device via SPDM session involves a switch back to NS Host and another invocation of RMI_PDEV_COMMUNICATE() API from Host but, for simplicity, the sequence shows direct message from RMM to Device.

![image](https://github.com/user-attachments/assets/7352b50a-506e-4126-91d6-d0437c61dbc5)

## Overall sequence for IDE Key refresh

Once an IDE Stream is setup and running, it would be needed to update the keys used for the IDE Link. The following diagram shows the overall sequence for IDE Key refresh. The below sequence assumes that EL3 implements blocking semantics for the SMC calls. 

![image](https://github.com/user-attachments/assets/09e183dd-3e6c-4645-a148-8abe6af22d3a)

# EL3 - RMM SMC interface for Root Port Key management

## Assumptions:

The RME System Architecture mandates the requirements for the IDE Key management (IDE-KM) interface hardware.  For the purpose of defining an EL3 ABI for programming this hardware, the following assumptions are made:

1. Several Streams can be setup using a single IDE-KM interface for a Root Port. It is up to EL3 to ensure that suitable exclusives are in place to access this interface from multiple CPUs.
2. If an IDE-KM interface is busy, then it is not possible to send a request on this interface. And in case the IDE-KM interface implements ACK replies for requests, then it is assumed that another request cannot be sent till an ACK for a previous request has arrived. EL3 will return busy error code ``E_RMM_AGAIN`` in both cases.
3. A single Stream ID is associated with one physical device. It is up to the caller to ensure that requests to a Stream ID are serialized and follow the proper sequence as mandated by the PCIe specification.
4. We expect most platforms to implement MMIO based IDE-RM interface. But it is possible for an IDE-KM for the Root port over a transport that involve request and response messages and this could have some inherent delays involved. This would mean that the EL3 SMC interface may need to support returning early prior to completion back to caller. Hence it is expected that the interface need to support returning early prior to completion back to caller (non-blocking).

## Design

The EL3 IDE Key mgmt SMCs can blocking (run to completion) or non-blocking (return prior to completion). It is upto the platform to choose the required behavior based on delays expected for IDE-KM interface requests. If the IDE-KM is available, the request was programmed successfully, then the request SMCs return ``E_RMM_OK`` or other error code based on the status of the request.

In case the IDE-KM hardware interface is busy or there is delay in the request it is recommended for the request SMC to return back to the caller with busy error code ``E_RMM_AGAIN``. The caller needs to try the same IDE KM request again later.

For non-blocking semantics, EL3 is required to maintain some state for each supported Stream ID for a Root port. A new return code ``E_RMM_IN_PROGRESS`` is returned by each request SMC if it returns early prior to completion and new EL3_IDE_KM_POLL() SMC is added to poll the completion status..

![image](https://github.com/user-attachments/assets/f5609e02-d020-4662-a474-e73927a7002b)

On receipt of a request SMC for a particular Stream ID, EL3 transmits the IDE KM request to the Root Port. In order to return early prior to completion, EL3 transitions the Stream ID state to IN_PROGRESS and returns ``E_RMM_IN_PROGRESS`` back to the caller. When the ACK status reply is finally received on the IDE KM interface, EL3 records the completion status (SUCCESS, FAILURE) for the Stream ID and transitions the Stream ID state to REQUEST_ACKED [1].

This completion status for the Stream ID can be retrieved using the EL3_IDE_KM_POLL() SMC and once the completion status has been retrieved, EL3 would transition the Stream ID state back to NO_REQUEST state.

Since the state is maintained on a Stream ID basis, any further request to the same Stream ID after a completion status is available but not retrieved (i.e in REQUEST_ACKED state) will transition the state to IN_PROGRESS and the completion status will be reset. Note that, as mentioned in Assumptions (2), when the IDE KM interface is awaiting an ACK status reply, the IDE KM interface cannot accept new requests and hence any request SMC during this time will return back to the caller with busy error (``E_RMM_AGAIN``).

> [1] EL3 does not have an independent execution context. The receipt of the ACK status reply happens in the execution context of a request SMC or the EL3_IDE_KM_POLL() API.


## EL3-RMM IDE KM interface

### 1. EL3_IDE_KEY_PROG()

Set the key/IV info for a stream. The key is 256 bits and IV is 96 bits. The caller needs to call this SMC to program this key to the {Rx, Tx} ports and for each sub-stream corresponding to a single keyset.

| Reg | Name | Type | Desc |
| --- | ---  | ---  | ---  |
| X0  | FID  |      |      |
| X1  | ECAM address | ulong | Identify the root complex (RC). |
| X2  | RP ID        | ulong | Identify the RP within the RC   |
| X3  | Keyset [12]: Dir[11]: Substream[10:8]: Stream ID [7:0] | ulong | IDE selective stream informationKey set: can be 0 or 1unused bits MBZ. |
| X4  | KeqQW0       | ulong | Quad word of key [63:0]         |
| X5  | KeyQW1       | ulong | Quad word of key [127:64]       |
| X6  | KeyQW2       | ulong | Quad word of key [191:128]      |
| X7  | KeyQW3       | ulong | Quad word of key [255:192]      |
| X8  | IFVQW0       | ulong | Quad word of IV [63:0]          |
| X9  | IFVQW1       | ulong | Quad word of IV [95:64]         |

**Return values** 

``E_RMM_OK``/ ``E_RMM_FAULT`` -  The key programming is successful or not.  
``E_RMM_INVAL`` - Arguments are not correct.  
``E_RMM_AGAIN`` - The RP KM interface is busy, and the call needs to be retried.
``E_RMM_IN_PROGRESS`` - The request has been sent. The completion status needs to be queried using EL3_IDE_KM_POLL().

### 2. EL3_IDE_KEY_SET_GO()

Activate the IDE stream once all the keys have been programmed. The caller needs to ensure that the corresponding EL3_IDE_KEY_PROG() has succeeded prior to this call.

| Reg   | Name | Type | Desc |
| ---   | ---  | ---  | ---  |
| X0    | FID  |      |      |  
| X1    | ECAM address | ulong | Identify the root complex (RC). |
| X2    | RP ID        | ulong | Identify the RP within the RC   |
| X3    | Keyset [12]: Dir[11]: Substream[10:8]: Stream ID [7:0] | ulong | IDE selective stream information |

**Return values**

``E_RMM_OK``/ ``E_RMM_FAULT`` -  The key programming is successful or not.  
``E_RMM_INVAL`` - Arguments are not correct.  
``E_RMM_AGAIN`` - The RP KM interface is busy, and the call needs to be retried.
``E_RMM_IN_PROGRESS`` - The request has been sent. The completion status needs to be queried using EL3_IDE_KM_POLL().

### 3. EL3_IDE_KEY_SET_STOP()

Stop the IDE stream. This SMC is typically only used in tear down of the IDE Stream.

| Reg | Name | Type | Desc |
| --- | ---  | ---  | ---  |
| X0  | FID  |      |      |
| X1  | ECAM address | ulong | Identify the root complex (RC). |
| X2  | RP ID        | ulong | Identify the RP within the RC   |    
| X3  | Keyset [12]: Dir[11]: Substream[10:8]: Stream ID [7:0] | ulong | IDE selective stream information |

**Return values**

``E_RMM_OK``/ ``E_RMM_FAULT`` -  The key programming is successful or not.  
``E_RMM_INVAL`` - Arguments are not correct.  
``E_RMM_AGAIN`` - The RP KM interface is busy, and the call needs to be retried.
``E_RMM_IN_PROGRESS`` - The request has been sent. The completion status can be queried using EL3_IDE_KM_POLL() although not mandatory as this command should disable an IDE Stream.

### 4. EL3_IDE_KM_POLL()

Poll/Retrieve the completion status of the last request SMC. This SMC is only needed when the request SMC is implementing non-blocking semantics. When request SMC implements blocking semantics, this SMC always return ``E_RMM_NO_PENDING_REQ``.

| Reg | Name | Type | Desc |
| --- | ---  | ---  | ---  |
| X0  | FID  |      |      |
| X1  | ECAM address | ulong | Identify the root complex (RC). |
| X2  | RP ID        | ulong | Identify the RP within the RC   |
| X3  | StreamID     | ulong | The Stream ID to be polled.     |

**Return values**

``E_RMM_INVAL`` - Arguments are not correct.  
``E_RMM_NO_PENDING_REQ``  -  There is no pending IDE KM Request for this Stream ID.  
``E_RMM_IN_PROGRESS`` -  The IDE KM ACK status reply for the Stream ID is still pending.  
``E_RMM_OK``/ ``E_RMM_FAULT`` - The completion status for the Stream ID is retrieved. E_RMM_OK means the previous request completed successfully and E_RMM_FAULT means the request failed.
