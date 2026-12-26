
## RMP-D8 OSC Protocol Specification

This document defines the Open Sound Control (OSC 1.0) over UDP command structure, port assignment rules, packet framing, channel parameter mappings, and gain scaling for the Rupert Neve Designs **RMP-D8**.

---

## 1. Transport, UDP Ports & Packet Framing

* **Transport:** UDP (big-endian / network byte order for all 32-bit integers and floats).
* **UDP Port Assignment:** UDP ports are user-configurable using a **single-digit (`+1`) offset** between receive and transmit directions:
  * **Client → Device (Device Receive Port):** User-assigned base port `N` (e.g., `8000`)
  * **Device → Client (Device Transmit Port):** `N + 1` (e.g., `8001`)
* **Client Session Binding:** The RMP-D8 binds outbound traffic (`/ok_connect`, `/hb`, and parameter state updates) to the **source IP address of the most recent `/connect` packet**. If a new client sends `/connect`, the active destination IP updates to the new sender.
* **4-Byte Alignment:** Every OSC string (address pattern and type tag string) is null-terminated (`\0`) and padded with trailing `0x00` bytes to a multiple of **4 bytes** (32 bits). Even if a string's length is already a multiple of 4, at least one null terminator is required, meaning 1 to 4 null bytes are always appended.
* **Message Structure:**
  ```text
  <OSC Address Pattern (4-byte aligned string)>
  <OSC Type Tag String (4-byte aligned string, prefixed with ',')>
  <OSC Argument Data (4 bytes per 'i' or 'f' argument)>
  ```

---

## 2. System & Connection Endpoints

| Address Pattern | Type Tag | Direction | Argument | Description |
| :--- | :---: | :---: | :---: | :--- |
| `/connect` | `,` (or `,i`) | Client → Device (`Port N`) | None / `1` | Registers the sender's IP as the active client, triggers connection handshake, and requests full state sync of all 8 channels. |
| `/ok_connect` | `,` (or `,i`) | Device → Client (`Port N+1`) | None / `1` | Device acknowledgment sent in response to `/connect` confirming an active connection, followed by initial channel state updates. |
| `/hb` | `,` (or `,i`) | Device → Client (`Port N+1`) | None / `1` | Periodic heartbeat (`500 ms` interval) sent from the device to the bound client IP to indicate the unit remains online. |

### Connection Handshake Flow
1. **Discovery / Connect:** Client sends `/connect` to the RMP-D8 on the base UDP port (`N`, e.g., `8000`).
2. **Client Binding & Sync:** The RMP-D8 records the sender's source IP as the active client destination, replies on port `N + 1` (e.g., `8001`) with `/ok_connect`, and transmits the current parameter state (`/ch/<1-8>/<parameter>`) across all 8 channels.
3. **Device Heartbeat:** While bound, the RMP-D8 transmits `/hb` packets every `500 ms` to the bound client IP on port `N + 1`. Sending `/connect` from another IP rebinds outbound responses and heartbeats to that new IP.

---

## 3. Channel Control Endpoints

Channel endpoints follow the address pattern:

```text
/ch/<#>/<parameter>
```

* **`<#>`:** Channel index (`1` through `8`, or zero-padded `01` through `08` depending on client configuration; canonical device responses use `1`–`8`).
* **Toggle States:** All boolean/toggle parameters use 32-bit integer (`i`) values where **`1` = ON** and **`0` = OFF**.

| Address Pattern | Type Tag | Valid Values | Description |
| :--- | :---: | :---: | :--- |
| `/ch/<#>/48V` | `,i` | `0` (OFF), `1` (ON) | +48V Phantom Power |
| `/ch/<#>/hpf` | `,i` | `0` (OFF), `1` (ON) | High-Pass Filter |
| `/ch/<#>/pol` | `,i` | `0` (Normal), `1` (Inverted) | Polarity Invert |
| `/ch/<#>/pad` | `,i` | `0` (OFF), `1` (ON) | Input Pad |
| `/ch/<#>/line` | `,i` | `0` (Mic), `1` (Line) | Mic / Line Input Select |
| `/ch/<#>/gain` | `,f` | `0.2500` – `1.0000` | Preamp Gain (`0 dB` to `+60 dB` in `1 dB` steps) |

---

## 4. Gain Scaling & Lookup Table

The `/ch/<#>/gain` endpoint accepts a 32-bit IEEE-754 big-endian float (`f`) representing a **60 dB gain range (0 dB to +60 dB in 1 dB steps)** linearly mapped across **`0.2500` to `1.0000`** in **`0.0125` increments**:

* **Gain (dB) to OSC Float:**
  $$\text{Float} = 0.25 + (\text{Gain}_{\text{dB}} \times 0.0125)$$
* **OSC Float to Gain (dB):**
  $$\text{Gain}_{\text{dB}} = \frac{\text{Float} - 0.25}{0.0125} = 80 \times (\text{Float} - 0.25)$$

| Gain (dB) | OSC Float | Gain (dB) | OSC Float | Gain (dB) | OSC Float |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **0** | `0.2500` | **20** | `0.5000` | **40** | `0.7500` |
| **1** | `0.2625` | **21** | `0.5125` | **41** | `0.7625` |
| **2** | `0.2750` | **22** | `0.5250` | **42** | `0.7750` |
| **3** | `0.2875` | **23** | `0.5375` | **43** | `0.7875` |
| **4** | `0.3000` | **24** | `0.5500` | **44** | `0.8000` |
| **5** | `0.3125` | **25** | `0.5625` | **45** | `0.8125` |
| **6** | `0.3250` | **26** | `0.5750` | **46** | `0.8250` |
| **7** | `0.3375` | **27** | `0.5875` | **47** | `0.8375` |
| **8** | `0.3500` | **28** | `0.6000` | **48** | `0.8500` |
| **9** | `0.3625` | **29** | `0.6125` | **49** | `0.8625` |
| **10** | `0.3750` | **30** | `0.6250` | **50** | `0.8750` |
| **11** | `0.3875` | **31** | `0.6375` | **51** | `0.8875` |
| **12** | `0.4000` | **32** | `0.6500` | **52** | `0.9000` |
| **13** | `0.4125` | **33** | `0.6625` | **53** | `0.9125` |
| **14** | `0.4250` | **34** | `0.6750` | **54** | `0.9250` |
| **15** | `0.4375` | **35** | `0.6875` | **55** | `0.9375` |
| **16** | `0.4500` | **36** | `0.7000` | **56** | `0.9500` |
| **17** | `0.4625` | **37** | `0.7125` | **57** | `0.9625` |
| **18** | `0.4750` | **38** | `0.7250` | **58** | `0.9750` |
| **19** | `0.4875` | **39** | `0.7375` | **59** | `0.9875` |
| — | — | — | — | **60** | `1.0000` |

---

## 5. Binary Packet Examples

### Connection Acknowledgment (`/ok_connect`, no arguments)
* **Address (`/ok_connect` + 1 null byte = 12 bytes):**
  `2f 6f 6b 5f 63 6f 6e 6e 65 63 74 00`
* **Type Tag (`,` + 3 null bytes = 4 bytes):**
  `2c 00 00 00`
* **Total Packet Size:** `16 bytes`

### Enable +48V Phantom Power on Channel 1 (`/ch/1/48V`, `1`)
* **Address (`/ch/1/48V` + 3 null bytes = 12 bytes):**
  `2f 63 68 2f 31 2f 34 38 56 00 00 00`
* **Type Tag (`,i` + 2 null bytes = 4 bytes):**
  `2c 69 00 00`
* **Argument (`int32(1)` big-endian = 4 bytes):**
  `00 00 00 01`
* **Total Packet Size:** `20 bytes`

### Set Channel 1 Gain to +30 dB (`/ch/1/gain`, `0.6250f`)
* **Address (`/ch/1/gain` + 2 null bytes = 12 bytes):**
  `2f 63 68 2f 31 2f 67 61 69 6e 00 00`
* **Type Tag (`,f` + 2 null bytes = 4 bytes):**
  `2c 66 00 00`
* **Argument (`float32(0.625)` IEEE-754 big-endian = 4 bytes):**
  `3f 20 00 00`
* **Total Packet Size:** `20 bytes`

