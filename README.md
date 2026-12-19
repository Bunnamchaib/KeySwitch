# KeySwitch Pro

**Lightweight Thai–English Automatic Keyboard Correction Engine**

![Rust](https://img.shields.io/badge/Language-Rust-orange) ![Windows](https://img.shields.io/badge/Platform-Windows-blue) ![Offline](https://img.shields.io/badge/Design-Offline-green)

KeySwitch Pro คือแนวคิดโปรแกรมสลับภาษาและแก้ไขข้อความที่พิมพ์ผิดแป้น TH ↔ EN บน Windows ด้วย Rust โดยมุ่งเน้นความแม่นยำ ความเป็นส่วนตัว และการใช้ทรัพยากรต่ำ ทำงานเบื้องหลังผ่าน System Tray โดยไม่ต้องใช้ LLM หรือบริการ Cloud

> เอกสารนี้อธิบายสถาปัตยกรรมเป้าหมาย ไม่ใช่การรับรองว่าทุกโมดูลถูก implement หรือผ่านการทดสอบแล้ว

## Design Philosophy

**Safety First · Accuracy Second · Speed Third · Size Fourth · Privacy Always**

- ตรวจสิ่งที่เป็นไปไม่ได้ก่อนค้นหาสิ่งที่เป็นไปได้
- ใช้กฎโครงสร้างภาษาและพจนานุกรมร่วมกัน
- วิเคราะห์บริบทเฉพาะเมื่อจำเป็น
- ไม่มั่นใจให้คงข้อความเดิม ไม่แก้ไขโดยพลการ
- ประมวลผลภายในเครื่อง ไม่บันทึกประวัติการพิมพ์

## System Architecture

```mermaid
flowchart TD
    A[Windows Input Layer] --> B{Privacy and Application Guard}
    B -->|Unsafe or unknown| X[Pause / Block]
    B -->|Safe| C[Keyboard Layout Mapping]
    C --> D{Protected Pattern}
    D -->|Protected| K[Keep original]
    D -->|Normal| E[Numeric Encoding]
    E --> F[Transition Matrix + FSM]
    F --> G[Thai and English Dictionary]
    G --> H{Ambiguous candidate?}
    H -->|Yes| I[Context Engine 5-1-5]
    H -->|No| J[Decision Engine]
    I --> J
    J -->|KEEP| K
    J -->|PENDING| P[Bounded Pending Queue]
    P -->|New context| I
    J -->|BLOCK| X
    J -->|SWITCH| L{Safe Replacement Validation}
    L -->|Failed| K
    L -->|Passed| M[Replace text]
    M --> N[Safe Undo Transaction]
```

## 1. Numeric Language Engine

แทนตัวอักษรไทยแต่ละตัวด้วย Numeric ID แบบไม่สูญเสียข้อมูล ใช้ตาราง mapping ที่มี version และรองรับการแปลงกลับได้ ตัวอย่างรหัสทดลอง:

| อักษร | ID | อักษร | ID |
|---|---:|---|---:|
| ก | 01 | ะ | 45 |
| ฉ | 09 | ั | 46 |
| ท | 21 | า | 47 |
| น | 33 | ำ | 48 |
| ห | 39 | ้ | 65 |

| Input (EN layout) | Thai candidate | Numeric sequence |
|---|---|---|
| `Cyo` | ฉัน | 09 46 33 |
| `me` | ทำ | 21 48 |
| `test` | ะำหะ | 45 48 39 45 |

รหัสเป็นเพียง representation ไม่ได้เพิ่มความแม่นยำด้วยตัวเอง ต้องใช้กฎภาษาและพจนานุกรมประกอบ และกำหนด mapping ฉบับจริงให้ครอบคลุมอักขระที่รองรับทั้งหมด

### Transition Matrix

ใช้ bitset ตรวจคู่ตัวอักษรที่ผิดโครงสร้าง เช่น `ะ → ำ`, `ิ → ี`, `่ → ้` ในบริบทคำไทยปกติ หากมี 74 IDs ตารางคู่ใช้พื้นที่ ceil(74 × 74 / 8) = 685 bytes ไม่รวม metadata และกฎตำแหน่งอื่น

```mermaid
flowchart LR
    A[45: ะ] --> B[48: ำ]
    B --> C[39: ห]
    C --> D[45: ะ]
    A -. invalid start .-> X[Reject Thai candidate]
    B -. invalid pair .-> X
```

### Finite State Machine (FSM)

ตรวจตำแหน่งสระหน้า สระบน สระล่าง วรรณยุกต์ และองค์ประกอบพยางค์ โดยคำนึงถึงรอยต่อคำและ Unicode normalization ที่เหมาะสม ไม่ใช้กฎรายคู่เป็นตัวตัดสินความถูกต้องทั้งหมด และไม่ปฏิเสธคำใหม่เพียงเพราะไม่อยู่ในพจนานุกรม

## 2. Dual Dictionary & Collision Detection

ใช้ Thai Dictionary และ English Dictionary ยืนยัน candidate ทั้งสองภาษา ร่วมกับ Personal Dictionary, Protected Dictionary และ Word Frequency โดยพิจารณา Compact Trie หรือ FST สำหรับการค้นหาและตัดคำไทยที่ไม่มีช่องว่าง

| หลักฐาน | การตัดสินใจเบื้องต้น |
|---|---|
| `test` เป็นคำอังกฤษ แต่ ะำหะ ผิดโครงสร้างไทย | KEEP |
| `Cyo` ไม่ใช่คำอังกฤษทั่วไป แต่ ฉัน เป็นคำไทย | SWITCH หากผ่าน safety guard |
| `me` และ ทำ มีความหมายทั้งคู่ | PENDING / Context |
| ไม่พบทั้งสองภาษา | KEEP หรือรอหลักฐานเพิ่มเติม |

## 3. Context Engine 5–1–5

```mermaid
flowchart LR
    A[5 previous tokens] --> B[Ambiguous target]
    C[Up to 5 following tokens] --> B
    B --> D[Weighted context scoring]
    D --> E{Sufficient evidence?}
    E -->|Yes| F[Decision + Safety Guard]
    E -->|No| G[Pending or Keep]
```

ตัวอย่าง: `วันนี้ ฉัน คิด ว่า จะ me อาหาร ให้ ทุกคน กิน ด้วยกัน` → candidate `ทำ` มีบริบทภาษาไทยสนับสนุน ขณะที่ `Please help me` สนับสนุนการคงภาษาอังกฤษ

ให้น้ำหนักคำใกล้เป้าหมายมากกว่า เช่น 5, 4, 3, 2, 1 ตามระยะห่าง ค่าน้ำหนักเป็นสมมติฐานที่ต้องปรับจากชุดทดสอบ ไม่ใช่ความน่าจะเป็นที่ calibrate แล้ว

### RAM-only Ring Buffer

เก็บบริบทล่าสุดแบบจำกัดขนาด โดยใช้ Word ID, Language Flags, Confidence, Text Range, Context Generation ID และ State Flags รองรับ Pending Queue แบบ bounded สำหรับหลายคำกำกวม และเก็บข้อความต้นฉบับเท่าที่จำเป็นต่อการยืนยันการแก้ไข

คำในอนาคตยังไม่พร้อมใช้งานใน real time จึงประเมินจากบริบทที่มีอยู่ก่อน หากไม่พอให้รอได้สูงสุด 5 คำถัดไปภายในขอบเขตข้อความที่ยังตรวจสอบได้ เมื่อหมดอายุหรือบริบทเปลี่ยนให้ยกเลิก ห้ามแก้ย้อนหลังแบบเดาสุ่ม

## 4. Privacy & Safe Replacement

```mermaid
stateDiagram-v2
    [*] --> Paused
    Paused --> Active: Verified safe input
    Active --> Protected: Password or sensitive field
    Active --> Paused: Unknown focus or manual pause
    Active --> Pending: Ambiguous word
    Pending --> Active: Resolve or cancel
    Pending --> Protected: Sensitive field detected
    Pending --> Paused: Context invalidated
    Protected --> Active: Safe field verified
    Protected --> Paused: Safety unknown
    Active --> Error: Engine failure
    Error --> Paused: Recovery
```

เมื่อพบ Password / PIN ให้หยุดประมวลผลข้อความ ล้าง Context, Pending และ Undo buffers ไม่เรียนรู้หรือบันทึกข้อมูล และแจ้งเตือนครั้งเดียวต่อการเข้าสู่สถานะ:

> **ตรวจพบช่องรหัสผ่าน** — โปรแกรมหยุดทำงานชั่วคราวเพื่อความปลอดภัย ไม่มีการเปลี่ยนข้อความหรือจัดเก็บข้อมูลการพิมพ์

ใช้ Windows UI Automation (เช่น IsPassword), TSF และข้อมูล focus ตามความสามารถของโปรแกรมปลายทาง หากไม่สามารถยืนยันความปลอดภัยได้ ให้พักการประมวลผลข้อความ ไม่รับประกันว่าทุกแอปเปิดเผยสถานะช่องรหัสผ่าน

### Safety Rules

| เหตุการณ์ | การป้องกัน |
|---|---|
| เปลี่ยนหน้าต่าง / focus / control | ล้างบริบทและยกเลิก transaction |
| ย้าย caret / selection | ยกเลิก pending หาก range ไม่สามารถยืนยันได้ |
| Paste / Cut / Undo / Redo | invalidate context |
| Backspace / Delete | อัปเดตเฉพาะเมื่อยืนยันผลได้ มิฉะนั้นล้าง buffer |
| Password / PIN / unknown sensitive state | หยุดประมวลผลข้อความ |
| URL / Email / IP / Path / SKU / Token | Protected Pattern |
| Terminal / IDE / Remote Desktop | exclusion หรือจำกัดตามความสามารถที่ตรวจสอบได้ |
| Elevated application | ไม่ข้าม UIPI หรือยกระดับสิทธิเอง |
| Shift / Caps Lock / AltGr / IME | ตรวจสถานะจริงและพักเมื่อไม่รองรับ |
| Injected events | ป้องกัน feedback loop |
| Sleep / Resume / Lock | reset context และตรวจ focus ใหม่ |
| Queue overflow / crash | fail open สำหรับการพิมพ์ปกติ แต่ fail closed สำหรับการแก้ไข |

ก่อน commit การแก้ไข ตรวจ identity ของหน้าต่างและ control, generation ID, original text, range, selection และ privacy state ซ้ำ ใช้ TSF edit session หรือ text API ที่รองรับการแก้ไข range อย่างปลอดภัย ไม่ใช้การกด Backspace ย้อนหลังโดยไม่ยืนยันข้อความจริง หากไม่รองรับให้คงข้อความเดิม

## 5. Decision Engine

| State | Meaning |
|---|---|
| SWITCH | มีหลักฐานเพียงพอและผ่าน safety guard |
| KEEP | คงข้อความเดิม |
| PENDING | รอหลักฐานเพิ่มเติมแบบจำกัดเวลาและขนาด |
| BLOCK | ห้ามประมวลผลหรือแก้ไขตามข้อกำหนดความปลอดภัย |

คะแนนจาก numeric rules, dictionary, frequency และ context ต้องผ่านการ calibration ด้วยข้อมูลทดสอบจริง Safety guard มีสิทธิเหนือคะแนนเสมอ

## 6. Dictionary Compression & Sharing

```mermaid
flowchart LR
    A[Selected dictionary entries] --> B[Privacy filter]
    B --> C[Versioned numeric encoding]
    C --> D[Compress + checksum]
    D --> E[Shareable dictionary file]
    E --> F[Bounded decompression + validation]
    F --> G[Collision scan + import preview]
    G --> H[User-approved merge]
    H --> I[Atomic update + rollback]
```

ใช้ binary IDs หรือ compact FST เพื่อลดข้อมูลซ้ำ พิจารณา Zstandard หรือทางเลือกที่เล็กกว่าโดยวัดขนาด EXE และความเร็วจริง จำกัดขนาดก่อนและหลัง decompression ตรวจ schema และ version; checksum ตรวจความเสียหายแต่ไม่ยืนยันตัวตนผู้ส่ง ไฟล์นำเข้าต้องเป็นข้อมูลเท่านั้น ไม่รวม script, password, context หรือประวัติการพิมพ์

## Technology Stack (Proposed)

| Layer | Technology / Approach |
|---|---|
| Core | Rust, static mapping tables, bounded data structures |
| Windows integration | Win32, UI Automation, TSF, keyboard layout APIs |
| Input monitoring | Lightweight keyboard event handling; no blocking I/O in hook |
| Language rules | Numeric IDs, bitset, FSM |
| Dictionary | Compact Trie / FST, frequency metadata |
| Context | Ring Buffer, bounded pending queue, weighted scoring |
| UI | Native Windows System Tray, minimal settings, notifications |
| Sharing | Versioned binary format, optional compression, atomic import |
| Stability | Single-instance mutex, transaction guard, graceful cleanup |
| Quality | cargo fmt, clippy, test, release benchmarks |

การเลือก crate และวิธี integration ต้องอ้างอิง source code จริง โดย TSF integration อาจมีข้อกำหนดด้านการลงทะเบียนหรือ component เพิ่มเติมที่ต้องตรวจสอบกับเป้าหมาย Single EXE

## Performance & Accuracy Targets

| Metric | Engineering target (not measured) |
|---|---|
| Distribution | Single EXE หาก integration รองรับ |
| EXE size | < 5 MB หากทำได้ |
| Idle RAM | < 10 MB หากทำได้ |
| Idle CPU | Near 0% |
| Common word analysis | < 1 ms |
| Conversion precision | ≥ 99.5% target |
| Network | Offline |
| Raw typing history on disk | None |

ต้องวัด precision, recall, false positive rate, abstention rate และ latency แยกกัน เพื่อไม่ให้คะแนนสูงจากการไม่แก้ข้อความเลย ทดสอบกับข้อมูลไทย อังกฤษ ภาษาผสม คำกำกวม ชื่อเฉพาะ และข้อความที่ต้องป้องกัน รวมถึง Notepad, Chrome, Edge, Word, Excel และ VS Code ตามระดับการรองรับจริง

## Development Roadmap

- [ ] Audit existing Rust implementation and map completed features
- [ ] Verify layout mapping and numeric round-trip
- [ ] Implement / validate transition rules and Thai FSM
- [ ] Validate dual dictionaries and segmentation
- [ ] Implement bounded context and collision resolution
- [ ] Verify privacy guards and safe text replacement
- [ ] Validate undo, dictionary import/export and rollback
- [ ] Verify tray states and Windows compatibility
- [ ] Run regression tests and publish measured benchmarks

รายการข้างต้นเป็น checklist สำหรับตรวจสอบกับ repository จริง ไม่ได้ระบุว่างานที่มีอยู่แล้วต้องเขียนใหม่

## Known Limitations

- คำที่มีความหมายทั้งสองภาษาบางคำยังตัดสินไม่ได้แม้มีบริบท
- ภาษาไทยไม่มีขอบเขตคำชัดเจนเสมอ และพจนานุกรมไม่ครอบคลุมทุกคำ
- Windows แต่ละแอปเปิดเผย text range และ secure input state แตกต่างกัน
- การรอคำถัดไปเพิ่ม latency และอาจทำให้ไม่สามารถแก้ย้อนหลังได้อย่างปลอดภัย
- เป้าหมายขนาดและความแม่นยำต้องยืนยันด้วย benchmark จริง

---

**KeySwitch Pro — Correct the layout, respect the intent.**
