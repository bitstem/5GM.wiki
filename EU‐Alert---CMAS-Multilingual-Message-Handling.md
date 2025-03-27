This pages summarizes how to implement multilingual Cell Broadcast warnings (CMAS/EU-Alert) using message identifiers and data coding schemes, according to:

- **3GPP TS 23.041** (Cell Broadcast Service)
- **3GPP TS 23.038** (Alphabets and language indicators)
- **ETSI TS 102 900** (EU-Alert requirements)

---

## 📘 Overview

When broadcasting EU-Alert/CMAS messages in multiple languages, the CBC and eNodeB must:

- Use distinct **Message Identifiers** for *local language* vs *additional language* variants
- Encode the language explicitly using the **Data Coding Scheme (DCS)**
- Assign the **same Serial Number** to all language variants

---

## 📛 Message Identifiers

Defined in **3GPP TS 23.041 §9.4.1.2.2**:

| Range         | Purpose                   | Behavior           |
|---------------|----------------------------|---------------------|
| 4370–4382     | Local language alerts      | Always displayed    |
| 4383–4395     | Additional language alerts | Filtered by language |

For example:
- **4371**: EU-Alert Level 2 (Extreme Alert), *local language* → always shown
- **4384**: EU-Alert Level 2, *additional language* → shown *if UE language matches DCS*

---

## 🧠 Data Coding Scheme (DCS)

The `dataCodingScheme` field defines:
- The **encoding** (GSM-7, UCS2)
- Whether a **language indication** is present

Per **3GPP TS 23.038**:
- GSM-7 + language: DCS `0x10` to `0x17`
- UCS2 + language: DCS `0x48`
- Message begins with **2-character ISO 639 language code** (e.g. `"en"`, `"fr"`)

---

## 📏 Message Length Constraints

Warning messages transmitted via the air interface (SIB12) are paged and segmented.

- Each **WarningMessageSegment** can carry **up to 82 bytes**
- Maximum of **15 segments** per message

Depending on encoding:

| Encoding | Language Indicator | Characters per Segment | Max Characters |
|----------|---------------------|--------------------------|----------------|
| GSM-7    | No                  | 93                       | 1395           |
| GSM-7    | Yes (2-char prefix + CR) | 90                       | 1350           |
| UCS2     | No                  | 41                       | 615            |
| UCS2     | Yes (2-char GSM-7 prefix + padding) | 40                       | 600            |

All variants sharing the same Serial Number are segmented separately but must fit within this limit.

---

## ✅ UE Behavior

- UE groups messages by **Serial Number**
- For a given Serial Number:
  - If a **local language** variant (4370–4382) is received → it **must be displayed**, regardless of DCS
  - If **additional language** variants (4383–4395) are received → the UE displays **only the one matching the user’s preferred language** (based on DCS language indicator)

If no language match exists, the UE may:
- Display the first received variant
- Or suppress display entirely (vendor-specific)

---

## 💡 Implementation Summary

At the **CBC**:
- Transmit one message with a **local-language Message ID** (e.g. 4371) → mandatory
- Transmit additional messages with **alternate-language Message IDs** (e.g. 4384, 4385…) → optional
- Use **identical Serial Numbers** for all variants
- Encode each variant using the correct **DCS with language indicator**

At the **eNodeB**:
- Transmit all variants via SIB12
- Preserve ordering and segmentation
